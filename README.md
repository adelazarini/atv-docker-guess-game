# Jogo de Adivinhação com Flask — Docker Compose

Jogo de adivinhação (backend Flask + frontend React + Postgres) executado com Docker Compose.
O jogador cria um jogo com uma frase secreta e outro jogador tenta adivinhá-la, recebendo feedback sobre as letras corretas e suas posições.

## Acesso após subir

Depois do `docker compose up -d --build`, acesse:

**http://localhost:8080**

(Frontend em `/`, telas `/maker` e `/breaker`. A porta pode ser mudada em `HTTP_PORT` no `.env`.)

## Arquitetura

```
 navegador ──:8080──► web (NGINX) ──┬──► backend (Flask) réplica 1 ─┐
                      │             ├──► backend (Flask) réplica 2 ─┼──► db (Postgres)
                      │             └──► backend (Flask) réplica 3 ─┘        │
                      └─ serve o build do React                        volume pgdata
```

| Serviço   | Build / imagem        | Função                                                                  |
|-----------|-----------------------|-------------------------------------------------------------------------|
| `web`     | `frontend/Dockerfile` | NGINX: serve o React e faz proxy reverso + balanceamento para o backend |
| `backend` | `Dockerfile.backend`  | Aplicação Flask (3 réplicas, porta interna 5000)                        |
| `db`      | `postgres`            | Banco de dados, com dados em volume persistente                         |

## Opções de design

- **Três serviços independentes.** Cada componente pode ser atualizado ou escalado sem afetar os outros.
- **NGINX como único ponto de entrada.** Serve os arquivos estáticos do React e encaminha `/create`, `/guess/<id>` e `/health` ao backend. Backend e banco **não** publicam portas no host; só o NGINX expõe a porta 8080.
- **React com URLs relativas.** O build do frontend é feito com `REACT_APP_BACKEND_URL=""`, então o navegador chama `/create` e `/guess/<id>` no mesmo endereço em que abriu a página. Funciona em qualquer host/porta, sem recompilar.
- **Build multi-stage no frontend.** O estágio Node compila o React; a imagem final é só NGINX + arquivos estáticos (pequena).
- **Rede dedicada (`guess-net`).** Os containers se falam pelo nome do serviço (`db`, `backend`) usando o DNS interno do Docker.
- **Volume nomeado `pgdata`.** Os dados do Postgres ficam em `/var/lib/postgresql/data`, fora do ciclo de vida do container: atualizar ou recriar o container não perde os jogos.
- **Balanceamento de carga.** O serviço `backend` roda com `BACKEND_REPLICAS` réplicas (padrão 3). O NGINX usa o resolver do Docker (`127.0.0.11`, `valid=5s`) para resolver o nome `backend` e distribui as requisições entre os IPs das réplicas (round-robin). Como o nome é re-resolvido a cada poucos segundos, réplicas reiniciadas ou escaladas entram no balanceamento sem reiniciar o NGINX.
- **Resiliência.**
  - `restart: always` em todos os serviços: se um container cair, o Docker o reinicia.
  - `healthcheck` no Postgres (`pg_isready`) e no backend (`/health`).
  - `depends_on` com `service_healthy`: o backend só inicia com o banco pronto e o NGINX só inicia com o backend saudável.
- **Sem alterar o código da aplicação.** O backend é configurado só por variáveis de ambiente (as mesmas do `start-backend.sh`), com `FLASK_DB_HOST=db` no lugar de `localhost`. A tabela `game` é criada pelo próprio backend (`CREATE TABLE IF NOT EXISTS`). Se uma réplica falhar na criação simultânea da tabela durante o primeiro boot, o `restart: always` a reinicia e ela sobe normalmente.
- **Configuração central em `.env`.** Versões das imagens, credenciais, réplicas e porta ficam em um único arquivo.

## Estrutura dos arquivos de Docker

```
├── docker-compose.yml     # orquestração dos serviços
├── Dockerfile.backend     # imagem do backend Flask (Python 3.12)
├── frontend/Dockerfile    # build do React (Node 18) + NGINX
├── nginx/default.conf     # proxy reverso e balanceamento de carga
├── .env                   # versões, credenciais, réplicas, porta
└── .dockerignore
```

> `frontend/default.conf` (já existente no repositório original) não é usado; o NGINX usa `nginx/default.conf`.

## Como instalar e rodar

Pré-requisitos: Docker e Docker Compose v2 (`docker compose version`).

1. Clone o repositório:

   ```bash
   git clone <URL-DO-SEU-REPOSITORIO>
   cd guess_game
   ```

2. (Opcional) Ajuste versões/credenciais no `.env`.

3. Construa e suba tudo:

   ```bash
   docker compose up -d --build
   ```

4. Acompanhe:

   ```bash
   docker compose ps
   docker compose logs -f backend
   ```

5. Acesse **http://localhost:8080**.

Para parar:

```bash
docker compose down       # remove os containers e mantém os dados
docker compose down -v    # remove também o volume (apaga os jogos)
```

## Como atualizar os componentes (trocando a versão da imagem)

Nenhum componente tem versão fixa no código. Todas as versões ficam no arquivo `.env` e são repassadas ao `docker-compose.yml` e aos Dockerfiles por variáveis (`image: postgres:${POSTGRES_VERSION}`, `ARG NGINX_VERSION`, etc.). Para atualizar, basta **editar uma linha do `.env` e reexecutar o compose**, sem mudar código nem arquivos de configuração.

| Componente | Variável no `.env` | Valor atual | Onde é usada |
|---|---|---|---|
| Banco de dados (Postgres) | `POSTGRES_VERSION` | `16-alpine` | `image: postgres:${POSTGRES_VERSION}` |
| Proxy reverso / servidor do frontend (NGINX) | `NGINX_VERSION` | `1.27-alpine` | `ARG` em `frontend/Dockerfile` (imagem final) |
| Build do frontend (Node) | `NODE_VERSION` | `18` | `ARG` em `frontend/Dockerfile` (estágio de build) |
| Backend (Python) | `PYTHON_VERSION` | `3.12-slim` | `ARG` em `Dockerfile.backend` |
| Tag das imagens da aplicação | `APP_VERSION` | `1.0.0` | `guess-backend:${APP_VERSION}` e `guess-web:${APP_VERSION}` |

### Passo a passo

1. Edite a variável desejada no `.env`. Por exemplo, para atualizar o NGINX:

   ```env
   NGINX_VERSION=1.27.3-alpine
   ```

2. Reconstrua e reaplique:

   ```bash
   docker compose up -d --build
   ```

3. Confira:

   ```bash
   docker compose ps
   ```

O Compose recria **somente os serviços cuja imagem ou configuração mudou**. Os demais continuam rodando e o volume `pgdata` é preservado.

### Exemplos por componente

- **Postgres:** `POSTGRES_VERSION=16.4-alpine` e `docker compose up -d`. Os dados continuam no volume `pgdata`. Observação: troca de versão *major* (ex.: 16 para 17) exige migração dos dados com `pg_dump`/`pg_restore`, pois o formato do diretório de dados muda.
- **NGINX:** `NGINX_VERSION=1.27.3-alpine` e `docker compose up -d --build web`.
- **Frontend (Node de build):** `NODE_VERSION=20` e `docker compose up -d --build web`.
- **Backend (Python):** `PYTHON_VERSION=3.11-slim` e `docker compose up -d --build backend`. As 3 réplicas são recriadas.
- **Nova versão da aplicação:** `APP_VERSION=1.1.0` e `docker compose up -d --build`. As imagens passam a ser marcadas como `guess-backend:1.1.0` e `guess-web:1.1.0`, e a versão anterior continua disponível localmente para rollback (basta voltar o valor no `.env`).

### Escalar o backend

Altere `BACKEND_REPLICAS` no `.env` (por exemplo, `5`) e rode `docker compose up -d`. O NGINX descobre as novas réplicas em até 5 segundos, sem reiniciar.

### Rollback

Se algo der errado, volte o valor anterior no `.env` e rode `docker compose up -d --build`.

## Como verificar a resiliência

```bash
# Reinício automático: derrube um backend e veja ele voltar
docker compose ps
docker kill <nome-de-um-container-backend>
docker compose ps

# Persistência: crie um jogo, reinicie tudo e jogue com o mesmo game_id
docker compose down
docker compose up -d

# Balanceamento: veja as requisições chegando em réplicas diferentes
docker compose logs -f backend
```

## Problemas comuns

- **`port is already allocated` na porta 8080:** outra aplicação já usa a porta. Libere-a ou mude `HTTP_PORT` no `.env` (por exemplo, `HTTP_PORT=8081`) e rode `docker compose up -d`. O acesso passa a ser `http://localhost:8081`.
- **`web` não sobe:** ele espera os backends ficarem `healthy`. Aguarde cerca de 30 segundos e confira com `docker compose ps`.
- **Ver logs de um serviço:** `docker compose logs -f backend` (ou `web`, `db`).
- **Começar do zero (apaga os dados):** `docker compose down -v && docker compose up -d --build`.

---

# Execução local (sem Docker) e detalhes do jogo

Este é um simples jogo de adivinhação desenvolvido utilizando o framework Flask. O jogador deve adivinhar uma senha criada aleatoriamente, e o sistema fornecerá feedback sobre o número de letras corretas e suas respectivas posições.

## Funcionalidades

- Criação de um novo jogo com uma senha fornecida pelo usuário.
- Adivinhe a senha e receba feedback se as letras estão corretas e/ou em posições corretas.
- As senhas são armazenadas  utilizando base64.
- As adivinhações incorretas retornam uma mensagem com dicas.
  
## Requisitos

- Python 3.8+ - 3.12
- Flask
- Um banco de dados local (ou um mecanismo de armazenamento configurado em `current_app.db`)
- node 18.17.0

## Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/fams/guess_game.git
   cd guess-game
   ```

2. Crie um ambiente virtual e ative-o:

   ```bash
   python3 -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate  # Windows
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure o banco de dados com as variáveis de ambiente no arquivo start-backend.sh
    1. Para sqlite

        ```bash
            export FLASK_APP="run.py"
            export FLASK_DB_TYPE="sqlite"            # Use SQLITE
            export FLASK_DB_PATH="caminho/db.sqlite" # caminho do banco
        ```

    2. Para Postgres

        ```bash
            export FLASK_APP="run.py"
            export FLASK_DB_TYPE="postgres"       # Use postgres
            export FLASK_DB_USER="postgres"       # Usuário do banco
            export FLASK_DB_NAME="postgres"       # Nome do Banco
            export FLASK_DB_PASSWORD="secretpass" # Senha do banco
            export FLASK_DB_HOST="localhost"      # Hostname
            export FLASK_DB_PORT="5432"           # Porta
        ```

    3. Para DynamoDB

        ```bash
        export FLASK_APP="run.py"
        export FLASK_DB_TYPE="dynamodb"       # Use postgres
        export AWS_DEFAULT_REGION="us-east-1" # AWS region
        export AWS_ACCESS_KEY_ID="FAKEACCESSKEY123456" 
        export AWS_SECRET_ACCESS_KEY="FakeSecretAccessKey987654321"
        export AWS_SESSION_TOKEN="FakeSessionTokenABCDEFGHIJKLMNOPQRSTUVXYZ1234567890"
        ```

5. Execute o backend

   ```bash
   ./start-backend.sh &
   ```

6. Cuidado! verifique se o seu linux está lendo o arquivo .sh com fim de linha do windows CRLF. Para verificar utilize o vim -b start-backend.sh

## Frontend
No diretorio de frontend

1. Instale o node com o nvm. Se não tiver o nvm instalado, siga o [tutorial](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)

    ```bash
    nvm install 18.17.0
    nvm use 18.17.0
    # Habilite o yarn
    corepack enable
    ```

2. Instale as dependências do node com o npm:

    ```bash
    npm install
    ```

3. Exporte a url onde está executando o backend e execute o backend.

   ```bash
    export REACT_APP_BACKEND_URL=http://localhost:5000
    yarn start
   ```

## Como Jogar

### 1. Criar um novo jogo

Acesse a url do frontend (no Docker: http://localhost:8080; sem Docker: http://localhost:3000)

Digite uma frase secreta

Envie

Salve o game-id


### 2. Adivinhar a senha

Acesse a url do frontend (no Docker: http://localhost:8080; sem Docker: http://localhost:3000)

Vá para o endponint breaker

entre com o game_id que foi gerado pelo Creator

Tente adivinhar

## Estrutura do Código

### Rotas:

- **`/create`**: Cria um novo jogo. Armazena a senha codificada em base64 e retorna um `game_id`.
- **`/guess/<game_id>`**: Permite ao usuário adivinhar a senha. Compara a adivinhação com a senha armazenada e retorna o resultado.

### Classes Importantes:

- **`Guess`**: Classe responsável por gerenciar a lógica de comparação entre a senha e a tentativa do jogador.
- **`WrongAttempt`**: Exceção personalizada que é levantada quando a tentativa está incorreta.



## Melhorias Futuras

- Implementar autenticação de usuário para salvar e carregar jogos.
- Adicionar limite de tentativas.
- Melhorar a interface de feedback para as tentativas de adivinhação.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).

