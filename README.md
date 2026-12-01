# Jogo de Adivinhação com Flask — Docker Compose

Jogo de adivinhação usando backend em Flask, frontend em React e banco Postgres, tudo rodando com Docker Compose.
Um jogador cria uma partida com uma frase secreta e o outro tenta adivinhar, recebendo dicas das letras corretas e das posições.

## Acesso

Depois de rodar `docker compose up -d --build`, é só abrir no navegador:

**http://localhost:8080**

O frontend fica em `/` (com as rotas `/maker` e `/breaker`). Se precisar mudar a porta, basta alterar `HTTP_PORT` no arquivo `.env`.

## Arquitetura

```
 navegador ──:8080──► web (NGINX) ──┬──► backend (Flask) réplica 1 ─┐
                      │             ├──► backend (Flask) réplica 2 ─┼──► db (Postgres)
                      │             └──► backend (Flask) réplica 3 ─┘        │
                      └─ serve o build do React                        volume pgdata
```

| Serviço   | Build / imagem        | Função                                                                  |
|-----------|-----------------------|-------------------------------------------------------------------------|
| `web`     | `frontend/Dockerfile` | NGINX servindo o React + proxy reverso com balanceamento para o backend |
| `backend` | `Dockerfile.backend`  | Backend em Flask (3 réplicas na porta interna 5000)                     |
| `db`      | `postgres`            | Banco Postgres com volume persistente                                   |

## Decisões de configuração

- **Serviços separados:** `web`, `backend` e `db` rodam independentes, então dá para atualizar ou escalar cada um sem mexer nos outros.
- **NGINX na entrada:** só o NGINX expõe a porta 8080 no host. O backend e o banco ficam só na rede interna. O NGINX entrega os estáticos do React e repassa `/create`, `/guess/<id>` e `/health` para o backend.
- **URLs relativas no React:** o build do frontend usa `REACT_APP_BACKEND_URL=""`, então o navegador chama `/create` e `/guess/<id>` no mesmo host/porta em que a página abriu. Assim funciona em qualquer endereço ou porta sem ter que recompilar.
- **Multi-stage build no frontend:** o Node é usado só para gerar o build do React; a imagem final leva apenas o NGINX e os arquivos estáticos.
- **Rede `guess-net`:** os containers se comunicam pelo nome do serviço (`db`, `backend`) usando o DNS interno do Docker.
- **Volume `pgdata`:** os dados do Postgres ficam em `/var/lib/postgresql/data` fora do container, então recriar ou atualizar o container não apaga os jogos.
- **Balanceamento de carga:** o backend sobe com `BACKEND_REPLICAS` réplicas (padrão 3). O NGINX usa o resolver do Docker (`127.0.0.11`, `valid=5s`) para resolver `backend` e distribuir as requisições em round-robin. Como o DNS é revalidado a cada 5s, se alguma réplica reiniciar ou o serviço for escalado, o NGINX passa a enxergar os novos IPs sem precisar reiniciar.
- **Resiliência:**
  - `restart: always` em todos os serviços para subir de novo caso algum container caia.
  - `healthcheck` no Postgres (`pg_isready`) e no backend (`/health`).
  - `depends_on` com `service_healthy`, garantindo que o backend só suba depois do banco pronto e o NGINX só suba quando o backend estiver saudável.
- **Sem mexer no código da app:** o backend usa só as variáveis de ambiente (as mesmas do `start-backend.sh`), trocando `FLASK_DB_HOST` para `db`. A tabela `game` é criada pelo próprio backend (`CREATE TABLE IF NOT EXISTS`). Se acontecer de duas réplicas tentarem criar a tabela ao mesmo tempo no primeiro boot e uma falhar, o `restart: always` sobe ela de novo normalmente.
- **Configuração no `.env`:** versões das imagens, credenciais, número de réplicas e porta ficam centralizados no `.env`.

## Arquivos de Docker

```
├── docker-compose.yml     # orquestração dos serviços
├── Dockerfile.backend     # imagem do backend Flask (Python 3.12)
├── frontend/Dockerfile    # build do React (Node 18) + NGINX
├── nginx/default.conf     # proxy reverso e balanceamento de carga
├── .env                   # versões, credenciais, réplicas e porta
└── .dockerignore
```

> Obs.: o `frontend/default.conf` que já vinha no repositório original não é usado; o NGINX usa o `nginx/default.conf`.

## Como instalar e rodar

Você precisa do Docker e do Docker Compose v2 (`docker compose version`).

1. Clone o repositório:

   ```bash
   git clone https://github.com/adelazarini/atv-docker-guess-game
   cd guess_game
   ```

2. (Opcional) Ajuste versões ou credenciais no `.env`.

3. Faça o build e suba os containers:

   ```bash
   docker compose up -d --build
   ```

4. Para acompanhar o status e os logs:

   ```bash
   docker compose ps
   docker compose logs -f backend
   ```

5. Acesse **http://localhost:8080**.

Para derrubar os containers:

```bash
docker compose down       # remove os containers e mantém os dados
docker compose down -v    # remove também o volume (apaga os jogos)
```

## Como atualizar os componentes

As versões não ficam fixas nos arquivos; todas vêm do `.env` e entram no `docker-compose.yml` e nos Dockerfiles via variáveis (`image: postgres:${POSTGRES_VERSION}`, `ARG NGINX_VERSION`, etc.). Para atualizar algum componente, basta alterar a linha correspondente no `.env` e rodar o compose de novo.

| Componente | Variável no `.env` | Valor atual | Onde é usada |
|---|---|---|---|
| Banco de dados (Postgres) | `POSTGRES_VERSION` | `16-alpine` | `image: postgres:${POSTGRES_VERSION}` |
| Proxy reverso / frontend (NGINX) | `NGINX_VERSION` | `1.27-alpine` | `ARG` em `frontend/Dockerfile` (imagem final) |
| Build do frontend (Node) | `NODE_VERSION` | `18` | `ARG` em `frontend/Dockerfile` (estágio de build) |
| Backend (Python) | `PYTHON_VERSION` | `3.12-slim` | `ARG` em `Dockerfile.backend` |
| Tag das imagens da aplicação | `APP_VERSION` | `1.0.0` | `guess-backend:${APP_VERSION}` e `guess-web:${APP_VERSION}` |

### Passo a passo

1. Altere a variável no `.env` (exemplo atualizando o NGINX):

   ```env
   NGINX_VERSION=1.27.3-alpine
   ```

2. Reconstrua e suba novamente:

   ```bash
   docker compose up -d --build
   ```

3. Verifique se está tudo de pé:

   ```bash
   docker compose ps
   ```

O Compose recria só os serviços que tiveram alteração de imagem ou configuração; os outros continuam rodando e o volume `pgdata` é mantido.

### Exemplos por componente

- **Postgres:** `POSTGRES_VERSION=16.4-alpine` e `docker compose up -d`. Os dados continuam no volume `pgdata`. *(Nota: mudança de versão major, tipo 16 para 17, exige migração dos dados com `pg_dump`/`pg_restore`.)*
- **NGINX:** `NGINX_VERSION=1.27.3-alpine` e `docker compose up -d --build web`.
- **Frontend (Node do build):** `NODE_VERSION=20` e `docker compose up -d --build web`.
- **Backend (Python):** `PYTHON_VERSION=3.11-slim` e `docker compose up -d --build backend` (recria as 3 réplicas).
- **Nova versão da app:** `APP_VERSION=1.1.0` e `docker compose up -d --build`. As imagens passam a usar a tag `1.1.0` (`guess-backend:1.1.0` e `guess-web:1.1.0`) e a anterior continua local caso precise fazer rollback.

### Escalar o backend

Mude `BACKEND_REPLICAS` no `.env` (ex.: `5`) e rode `docker compose up -d`. O NGINX passa a mandar requisições para as novas réplicas em até 5 segundos, sem reiniciar.

### Rollback

Se algo der errado, volte o valor anterior no `.env` e rode `docker compose up -d --build`.

## Testando a resiliência

```bash
# Reinício automático: derrube uma réplica do backend e veja ela subir de novo
docker compose ps
docker kill <nome-de-um-container-backend>
docker compose ps

# Persistência: crie um jogo, derrube tudo, suba de novo e jogue com o mesmo game_id
docker compose down
docker compose up -d

# Balanceamento: acompanhe as requisições caindo em réplicas diferentes
docker compose logs -f backend
```

## Problemas comuns

- **`port is already allocated` na porta 8080:** alguma outra aplicação está usando a porta. Libere a porta ou mude `HTTP_PORT` no `.env` (ex.: `HTTP_PORT=8081`) e rode `docker compose up -d` (aí o acesso passa a ser `http://localhost:8081`).
- **`web` não sobe:** ele espera o backend ficar `healthy`. Aguarde uns 30 segundos e confira no `docker compose ps`.
- **Ver logs de um serviço:** `docker compose logs -f backend` (ou `web`, `db`).
- **Começar do zero (apagando os dados):** `docker compose down -v && docker compose up -d --build`.

---

# Execução local (sem Docker) e detalhes do jogo

Este é um simples jogo de adivinhação desenvolvido utilizando o framework Flask. O jogador deve adivinhar uma senha criada aleatoriamente, e o sistema fornecerá feedback sobre o número de letras corretas e suas respectivas posições.

## Funcionalidades

- Criação de um novo jogo com uma senha fornecida pelo usuário.
- Adivinhe a senha e receba feedback se as letras estão corretas e/ou em posições corretas.
- As senhas são armazenadas utilizando base64.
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
   venv\Scripts\activate     # Windows
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure o banco de dados com as variáveis de ambiente no arquivo `start-backend.sh`:

   1. Para sqlite:

      ```bash
      export FLASK_APP="run.py"
      export FLASK_DB_TYPE="sqlite"            # Use SQLITE
      export FLASK_DB_PATH="caminho/db.sqlite" # caminho do banco
      ```

   2. Para Postgres:

      ```bash
      export FLASK_APP="run.py"
      export FLASK_DB_TYPE="postgres"       # Use postgres
      export FLASK_DB_USER="postgres"       # Usuário do banco
      export FLASK_DB_NAME="postgres"       # Nome do Banco
      export FLASK_DB_PASSWORD="secretpass" # Senha do banco
      export FLASK_DB_HOST="localhost"      # Hostname
      export FLASK_DB_PORT="5432"           # Porta
      ```

   3. Para DynamoDB:

      ```bash
      export FLASK_APP="run.py"
      export FLASK_DB_TYPE="dynamodb"       # Use dynamodb
      export AWS_DEFAULT_REGION="us-east-1" # AWS region
      export AWS_ACCESS_KEY_ID="FAKEACCESSKEY123456"
      export AWS_SECRET_ACCESS_KEY="FakeSecretAccessKey987654321"
      export AWS_SESSION_TOKEN="FakeSessionTokenABCDEFGHIJKLMNOPQRSTUVXYZ1234567890"
      ```

5. Execute o backend:

   ```bash
   ./start-backend.sh &
   ```

6. Cuidado: verifique se o Linux não está lendo o arquivo `.sh` com fim de linha do Windows (CRLF). Para checar, use `vim -b start-backend.sh`.

## Frontend

No diretório `frontend`:

1. Instale o node com o nvm. Se não tiver o nvm instalado, siga o [tutorial](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating):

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

3. Exporte a URL onde o backend está rodando e suba o frontend:

   ```bash
   export REACT_APP_BACKEND_URL=http://localhost:5000
   yarn start
   ```

## Como Jogar

### 1. Criar um novo jogo

- Acesse a URL do frontend (no Docker: `http://localhost:8080`; sem Docker: `http://localhost:3000`)
- Digite uma frase secreta
- Envie
- Salve o `game_id`

### 2. Adivinhar a senha

- Acesse a URL do frontend (no Docker: `http://localhost:8080`; sem Docker: `http://localhost:3000`)
- Vá para o endpoint `/breaker`
- Entre com o `game_id` gerado pelo Creator
- Tente adivinhar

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