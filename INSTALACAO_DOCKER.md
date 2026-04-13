# Guia de Instalação - Evolution API com Docker

Este documento descreve o passo a passo completo para rodar a Evolution API localmente usando Docker Compose com **banco de dados externo**.

## Índice

- [Arquitetura da Instalação](#arquitetura-da-instalação)
- [Pré-requisitos](#pré-requisitos)
- [O que NÃO será executado](#o-que-não-será-executado)
- [O que SERÁ executado](#o-que-será-executado)
- [Passo a Passo da Instalação](#passo-a-passo-da-instalação)
- [Verificação da Instalação](#verificação-da-instalação)
- [Configurações Importantes](#configurações-importantes)
- [Uso da API](#uso-da-api)
- [Comandos Úteis](#comandos-úteis)
- [Troubleshooting](#troubleshooting)

---

## Arquitetura da Instalação

Esta configuração foi otimizada para usar **apenas os componentes essenciais no Docker**, conectando-se a um banco de dados PostgreSQL externo.

```
┌─────────────────────────────────────────────────┐
│          Docker Network (evolution-net)         │
│                                                  │
│  ┌──────────────┐      ┌──────────────┐        │
│  │              │      │              │        │
│  │  Redis       │      │  Evolution   │        │
│  │  (Cache)     │◄─────┤  API         │        │
│  │              │      │              │        │
│  │  Port: 6379  │      │  Port: 8080  │        │
│  │              │      │              │        │
│  └──────────────┘      └──────┬───────┘        │
│                               │                 │
└───────────────────────────────┼─────────────────┘
                                │
                ┌───────────────┼────────────────┐
                │               │                │
                │               ▼                │
                │    http://localhost:8080       │
                │    (API + Manager Web)         │
                │                                │
                │               │                │
                │               ▼                │
                │    PostgreSQL EXTERNO          │
                │    (seu banco existente)       │
                │                                │
                └────────────────────────────────┘
```

---

## Pré-requisitos

- ✅ Docker instalado (versão 20.x ou superior)
- ✅ Docker Compose instalado (versão 2.x ou superior)
- ✅ **Banco de dados PostgreSQL existente** (local ou cloud)
- ✅ Pelo menos 1GB de RAM disponível
- ✅ Porta 8080 disponível

### Requisitos do Banco de Dados Externo

Você precisa ter um banco PostgreSQL acessível com:
- PostgreSQL 12 ou superior
- Um database criado (ex: `evolution_db`)
- Credenciais de acesso (usuário e senha)
- Conexão acessível do Docker (pode precisar permitir conexões de 172.x.x.x no pg_hba.conf)

---

## O que NÃO será executado

Esta configuração **NÃO** executa os seguintes serviços no Docker:

### ❌ Frontend (evolution_frontend)
**Por quê?** O Evolution API já possui um **Manager Web integrado** acessível em `http://localhost:8080/manager`

- Não é necessário container separado de frontend
- O manager está disponível diretamente na porta 8080
- Interface web completa para gerenciar instâncias

### ❌ PostgreSQL (evolution-postgres)
**Por quê?** Você vai usar **seu próprio banco de dados PostgreSQL**

- Pode ser um PostgreSQL local
- Pode ser um banco em cloud (AWS RDS, Google Cloud SQL, etc)
- Pode ser um banco compartilhado com outras aplicações
- Você mantém controle total sobre backups e configurações

---

## O que SERÁ executado

Apenas **2 containers** serão executados:

### ✅ Evolution API
- Container: `evolution_api`
- Porta: `8080`
- Função: API REST + Manager Web integrado
- Dependências: Redis (cache)

### ✅ Redis
- Container: `evolution_redis`
- Porta: `6379` (interna)
- Função: Cache de dados e sessões

---

## Passo a Passo da Instalação

### Passo 1: Prepare seu Banco de Dados PostgreSQL

Certifique-se de que você tem:

1. **PostgreSQL rodando** (local ou remoto)
2. **Database criado**:
   ```sql
   CREATE DATABASE evolution_db;
   ```
3. **Credenciais de acesso** (usuário, senha, host, porta)
4. **Conexão permitida** do Docker (se necessário, ajuste `pg_hba.conf`)

**Exemplo de pg_hba.conf para permitir Docker:**
```conf
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host    evolution_db    postgres        172.16.0.0/12          md5
```

### Passo 2: Navegue até o Diretório do Projeto

```bash
cd /caminho/para/evolution-api
```

### Passo 3: Verifique o docker-compose.yaml

O arquivo `docker-compose.yaml` deve estar configurado assim:

```yaml
version: "3.8"

services:
  api:
    container_name: evolution_api
    image: evoapicloud/evolution-api:latest
    restart: always
    depends_on:
      - redis
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - evolution_instances:/evolution/instances
    networks:
      - evolution-net
    env_file:
      - .env
    expose:
      - "8080"

  # Frontend comentado - usando manager integrado na porta 8080
  # frontend:
  #   container_name: evolution_frontend
  #   ...

  redis:
    container_name: evolution_redis
    image: redis:latest
    restart: always
    command: >
      redis-server --port 6379 --appendonly yes
    volumes:
      - evolution_redis:/data
    networks:
      evolution-net:
        aliases:
          - evolution-redis
    expose:
      - "6379"

  # PostgreSQL comentado - usando banco externo
  # evolution-postgres:
  #   container_name: evolution_postgres
  #   ...

volumes:
  evolution_instances:
  evolution_redis:
  # postgres_data:  # Não é necessário

networks:
  evolution-net:
    name: evolution-net
    driver: bridge
```

Se precisar ajustar, os serviços `frontend` e `evolution-postgres` devem estar **comentados**.

### Passo 4: Configure o Arquivo .env

Crie ou edite o arquivo `.env` na raiz do projeto com **SUA connection string real**:

```bash
# Server Configuration
SERVER_NAME=evolution
SERVER_TYPE=http
SERVER_PORT=8080
SERVER_URL=http://localhost:8080

# Telemetry
TELEMETRY_ENABLED=true

# Cors
CORS_ORIGIN=*
CORS_METHODS=GET,POST,PUT,DELETE
CORS_CREDENTIALS=true

# Log Configuration
LOG_LEVEL=ERROR,WARN,DEBUG,INFO,LOG,VERBOSE,DARK,WEBHOOKS,WEBSOCKET
LOG_COLOR=true
LOG_BAILEYS=error

# Event Emitter
EVENT_EMITTER_MAX_LISTENERS=50

# Instance Management
DEL_INSTANCE=false

# ═══════════════════════════════════════════════════════════
# DATABASE CONFIGURATION - BANCO EXTERNO
# ═══════════════════════════════════════════════════════════
# ⚠️ IMPORTANTE: Substitua pela sua connection string real!
# ═══════════════════════════════════════════════════════════

DATABASE_PROVIDER=postgresql

# Formato da connection string:
# postgresql://USUARIO:SENHA@HOST:PORTA/DATABASE?schema=SCHEMA

# Exemplos de connection strings:

# 1. PostgreSQL local (host.docker.internal para acessar localhost do host)
# DATABASE_CONNECTION_URI=postgresql://postgres:sua_senha@host.docker.internal:5432/evolution_db?schema=evolution_api

# 2. PostgreSQL em servidor remoto
# DATABASE_CONNECTION_URI=postgresql://usuario:senha@192.168.1.100:5432/evolution_db?schema=evolution_api

# 3. PostgreSQL cloud (AWS RDS, exemplo)
# DATABASE_CONNECTION_URI=postgresql://admin:senha123@meu-db.abc123.us-east-1.rds.amazonaws.com:5432/evolution_db?schema=evolution_api

# 4. PostgreSQL com SSL
# DATABASE_CONNECTION_URI=postgresql://usuario:senha@host:5432/evolution_db?schema=evolution_api&sslmode=require

# ⬇️ CONFIGURE AQUI SUA CONNECTION STRING ⬇️
DATABASE_CONNECTION_URI=postgresql://usuario:senha@seu-host:5432/seu_database?schema=evolution_api

DATABASE_CONNECTION_CLIENT_NAME=evolution_exchange

# Database Save Options
DATABASE_SAVE_DATA_INSTANCE=true
DATABASE_SAVE_DATA_NEW_MESSAGE=true
DATABASE_SAVE_MESSAGE_UPDATE=true
DATABASE_SAVE_DATA_CONTACTS=true
DATABASE_SAVE_DATA_CHATS=true
DATABASE_SAVE_DATA_LABELS=true
DATABASE_SAVE_DATA_HISTORIC=true
DATABASE_SAVE_IS_ON_WHATSAPP=true
DATABASE_SAVE_IS_ON_WHATSAPP_DAYS=7
DATABASE_DELETE_MESSAGE=true

# Message Queue (desabilitadas por padrão)
RABBITMQ_ENABLED=false
SQS_ENABLED=false
KAFKA_ENABLED=false

# Events
WEBSOCKET_ENABLED=false
PUSHER_ENABLED=false

# WhatsApp Business API
WA_BUSINESS_TOKEN_WEBHOOK=evolution
WA_BUSINESS_URL=https://graph.facebook.com
WA_BUSINESS_VERSION=v20.0
WA_BUSINESS_LANGUAGE=en_US

# Global Webhook Settings
WEBHOOK_GLOBAL_ENABLED=false
WEBHOOK_GLOBAL_URL=''
WEBHOOK_GLOBAL_WEBHOOK_BY_EVENTS=false

# Session Configuration
CONFIG_SESSION_PHONE_CLIENT=Evolution API
CONFIG_SESSION_PHONE_NAME=Chrome

# QR Code Configuration
QRCODE_LIMIT=30
QRCODE_COLOR='#175197'

# Integrations (desabilitadas por padrão)
TYPEBOT_ENABLED=false
CHATWOOT_ENABLED=false
OPENAI_ENABLED=false
DIFY_ENABLED=false
N8N_ENABLED=false
EVOAI_ENABLED=false

# Cache Configuration (Redis)
CACHE_REDIS_ENABLED=true
CACHE_REDIS_URI=redis://evolution-redis:6379/6
CACHE_REDIS_TTL=604800
CACHE_REDIS_PREFIX_KEY=evolution
CACHE_REDIS_SAVE_INSTANCES=false
CACHE_LOCAL_ENABLED=false

# S3 Storage (desabilitado por padrão)
S3_ENABLED=false

# ═══════════════════════════════════════════════════════════
# AUTHENTICATION - API KEY GLOBAL
# ═══════════════════════════════════════════════════════════
# ⚠️ ALTERE ESTA CHAVE EM PRODUÇÃO!
# ═══════════════════════════════════════════════════════════
AUTHENTICATION_API_KEY=429683C4C977415CAAFCCE10F7D57E11
AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES=true
LANGUAGE=en
```

### 📌 Como Configurar a Connection String

A connection string segue o formato:
```
postgresql://USUARIO:SENHA@HOST:PORTA/DATABASE?schema=SCHEMA
```

**Componentes:**
- `USUARIO`: Usuário do PostgreSQL (ex: `postgres`)
- `SENHA`: Senha do usuário
- `HOST`: Endereço do servidor
  - **Local:** Use `host.docker.internal` (Docker acessa localhost do host)
  - **Remoto:** Use IP ou hostname (ex: `192.168.1.100` ou `meudb.com`)
- `PORTA`: Porta do PostgreSQL (padrão: `5432`)
- `DATABASE`: Nome do database criado (ex: `evolution_db`)
- `schema`: Schema dentro do database (use `evolution_api`)

**Exemplos práticos:**

| Cenário | Connection String |
|---------|-------------------|
| PostgreSQL local | `postgresql://postgres:minhasenha@host.docker.internal:5432/evolution_db?schema=evolution_api` |
| PostgreSQL no servidor 192.168.1.50 | `postgresql://evolution:senha123@192.168.1.50:5432/evolution_db?schema=evolution_api` |
| AWS RDS | `postgresql://admin:senhaRDS@meu-db.abc.us-east-1.rds.amazonaws.com:5432/evolution?schema=evolution_api` |
| Com SSL | `postgresql://user:pass@host:5432/db?schema=evolution_api&sslmode=require` |

### Passo 5: Pare Containers Antigos (se existirem)

```bash
# Para e remove containers e volumes antigos
docker-compose down -v
```

### Passo 6: Suba os Containers

```bash
# Sobe apenas API e Redis em modo detached (background)
docker-compose up -d
```

Saída esperada:
```
✔ Network evolution-net Created
✔ Volume "evolution-api_evolution_redis" Created
✔ Volume "evolution-api_evolution_instances" Created
✔ Container evolution_redis Started
✔ Container evolution_api Started
```

Note que **apenas 2 containers** serão criados (evolution_redis e evolution_api).

### Passo 7: Aguarde a Inicialização

```bash
# Aguarde cerca de 10-15 segundos para os serviços iniciarem
sleep 15
```

---

## Verificação da Instalação

### 1. Verificar Status dos Containers

```bash
docker-compose ps
```

Saída esperada:
```
NAME                 STATUS       PORTS
evolution_api        Up           127.0.0.1:8080->8080/tcp
evolution_redis      Up           6379/tcp
```

✅ **Apenas 2 containers devem estar rodando!**

### 2. Verificar Logs da API

```bash
docker-compose logs api | tail -30
```

Você deve ver algo como:
```
[Evolution API] v2.3.7 - LOG [SERVER] HTTP - ON: 8080
[Evolution API] v2.3.7 - INFO [WA MODULE] Module - ON
[Evolution API] v2.3.7 - INFO [PrismaRepository] Repository:Prisma - ON
[Evolution API] v2.3.7 - VERBOSE [Redis] redis ready
```

✅ **Se você vê "Repository:Prisma - ON", a conexão com o banco está OK!**

### 3. Testar a API

```bash
curl http://localhost:8080
```

Resposta esperada:
```json
{
  "status": 200,
  "message": "Welcome to the Evolution API, it is working!",
  "version": "2.3.7",
  "clientName": "evolution_exchange",
  "manager": "http://localhost:8080/manager",
  "documentation": "https://doc.evolution-api.com"
}
```

✅ **Se você viu esta resposta, a instalação foi bem-sucedida!**

### 4. Acessar o Manager Web

Abra no navegador:
```
http://localhost:8080/manager
```

Você verá a interface web do Evolution Manager integrada!

---

## Configurações Importantes

### Portas Utilizadas

| Serviço              | Porta Interna | Porta Externa  | Descrição              |
|----------------------|---------------|----------------|------------------------|
| evolution_api        | 8080          | 8080           | API REST + Manager Web |
| evolution_redis      | 6379          | -              | Cache (interno)        |

**Nota:** Apenas a porta 8080 é exposta para o host.

### Credenciais

**Redis:**
- Host interno: `evolution-redis:6379`
- Sem senha (apenas rede interna Docker)

**API Key Global:**
- Key: `429683C4C977415CAAFCCE10F7D57E11`
- Header: `apikey`
- ⚠️ **ALTERE EM PRODUÇÃO!**

**PostgreSQL:**
- Você gerencia seu próprio banco
- Connection string definida no `.env`

---

## Uso da API

### Endpoints Principais

**Health Check:**
```bash
curl http://localhost:8080
```

**Criar uma Instância do WhatsApp:**
```bash
curl -X POST http://localhost:8080/instance/create \
  -H "apikey: 429683C4C977415CAAFCCE10F7D57E11" \
  -H "Content-Type: application/json" \
  -d '{
    "instanceName": "minha-instancia",
    "qrcode": true
  }'
```

**Listar Instâncias:**
```bash
curl http://localhost:8080/instance/fetchInstances \
  -H "apikey: 429683C4C977415CAAFCCE10F7D57E11"
```

**Obter QR Code:**
```bash
curl http://localhost:8080/instance/connect/minha-instancia \
  -H "apikey: 429683C4C977415CAAFCCE10F7D57E11"
```

### Acessar Manager Web

**URL:** http://localhost:8080/manager

No manager você pode:
- ✅ Criar e gerenciar instâncias WhatsApp
- ✅ Visualizar QR Codes
- ✅ Monitorar status de conexões
- ✅ Configurar webhooks
- ✅ Gerenciar configurações

### Documentação Completa

Acesse a documentação oficial: https://doc.evolution-api.com

---

## Comandos Úteis

### Gerenciamento de Containers

```bash
# Ver status dos containers
docker-compose ps

# Ver logs de todos os serviços
docker-compose logs -f

# Ver logs apenas da API
docker-compose logs -f api

# Ver logs apenas do Redis
docker-compose logs -f redis

# Parar todos os containers
docker-compose down

# Parar e remover volumes (CUIDADO: apaga cache!)
docker-compose down -v

# Reiniciar um serviço específico
docker-compose restart api

# Reiniciar todos os serviços
docker-compose restart

# Reconstruir e subir containers
docker-compose up -d --build --force-recreate
```

### Acesso aos Containers

```bash
# Acessar shell do container da API
docker exec -it evolution_api /bin/bash

# Acessar Redis CLI
docker exec -it evolution_redis redis-cli

# Ver informações do Redis
docker exec -it evolution_redis redis-cli INFO
```

### Monitoramento

```bash
# Ver uso de recursos
docker stats

# Ver logs em tempo real com filtro
docker-compose logs -f api | grep ERROR

# Ver apenas últimas 50 linhas
docker-compose logs --tail=50 api

# Seguir logs com timestamp
docker-compose logs -f -t api
```

### Limpeza

```bash
# Remover containers parados
docker-compose down

# Remover volumes não utilizados
docker volume prune

# Remover tudo (containers, volumes, networks)
docker-compose down -v
docker system prune -a
```

---

## Troubleshooting

### Problema 1: Erro de Conexão com PostgreSQL

**Sintoma:**
```
Error: P1001: Can't reach database server
```

**Possíveis causas e soluções:**

#### 1.1 PostgreSQL local - Host incorreto

Se o PostgreSQL está rodando no seu **localhost**, você precisa usar `host.docker.internal`:

```bash
# ❌ Errado (não funciona no Docker)
DATABASE_CONNECTION_URI=postgresql://postgres:senha@localhost:5432/evolution_db?schema=evolution_api

# ✅ Correto (Docker acessa host)
DATABASE_CONNECTION_URI=postgresql://postgres:senha@host.docker.internal:5432/evolution_db?schema=evolution_api
```

#### 1.2 PostgreSQL não permite conexões externas

Verifique se o PostgreSQL aceita conexões de rede:

```bash
# 1. Edite postgresql.conf
listen_addresses = '*'  # ou '0.0.0.0'

# 2. Edite pg_hba.conf (adicione linha)
host    all    all    172.16.0.0/12    md5

# 3. Reinicie PostgreSQL
sudo systemctl restart postgresql
```

#### 1.3 Firewall bloqueando conexão

```bash
# Ubuntu/Debian - permitir porta 5432
sudo ufw allow 5432/tcp

# Mac - verificar firewall em System Preferences

# Testar conexão do container
docker exec -it evolution_api ping seu-host-postgresql
```

#### 1.4 Credenciais incorretas

Teste a connection string **fora do Docker**:

```bash
# Teste com psql
psql "postgresql://usuario:senha@host:5432/database"

# Se funcionar, copie exatamente para .env
```

### Problema 2: Erro de Autenticação no PostgreSQL

**Sintoma:**
```
Error: P1000: Authentication failed against database server
```

**Solução:**

```bash
# 1. Verifique usuário e senha
psql -U postgres -h localhost -d evolution_db
# Digite a senha e veja se conecta

# 2. Se funcionar, atualize .env com credenciais corretas
DATABASE_CONNECTION_URI=postgresql://postgres:SENHA_CORRETA@host.docker.internal:5432/evolution_db?schema=evolution_api

# 3. Recrie os containers
docker-compose down
docker-compose up -d
```

### Problema 3: Database não existe

**Sintoma:**
```
Error: P1003: Database evolution_db does not exist
```

**Solução:**

```bash
# Crie o database no PostgreSQL
psql -U postgres -h localhost

# No psql:
CREATE DATABASE evolution_db;
\q

# Atualize .env com o nome correto
DATABASE_CONNECTION_URI=postgresql://postgres:senha@host.docker.internal:5432/evolution_db?schema=evolution_api

# Reinicie containers
docker-compose restart api
```

### Problema 4: Schema migration errors

**Sintoma:**
```
Migration failed
```

**Solução:**

```bash
# 1. Verificar se o database está acessível
docker exec evolution_api npx prisma db push --schema ./prisma/postgresql-schema.prisma

# 2. Se persistir, executar migrations manualmente
docker exec evolution_api npx prisma migrate deploy --schema ./prisma/postgresql-schema.prisma

# 3. Ver logs detalhados
docker-compose logs -f api
```

### Problema 5: Container da API reiniciando constantemente

**Sintoma:**
```bash
docker-compose ps
# evolution_api   Restarting (1) X seconds ago
```

**Solução:**

```bash
# 1. Ver logs para identificar o erro
docker-compose logs api | tail -50

# 2. Causas comuns:
#    - Connection string inválida → corrigir .env
#    - Database inacessível → verificar conectividade
#    - Redis inacessível → verificar se evolution_redis está UP

# 3. Verificar se Redis está rodando
docker-compose ps redis

# 4. Testar conexão manualmente
docker run --rm --network evolution-net postgres:15 \
  psql "postgresql://usuario:senha@seu-host:5432/evolution_db"
```

### Problema 6: Porta 8080 já está em uso

**Sintoma:**
```
Error: Bind for 0.0.0.0:8080 failed: port is already allocated
```

**Solução:**

```bash
# Opção 1: Verificar qual processo está usando a porta
lsof -i :8080

# Parar o processo ou usar outra porta

# Opção 2: Alterar a porta no docker-compose.yaml
# Edite o arquivo e mude de:
#   - "127.0.0.1:8080:8080"
# Para:
#   - "127.0.0.1:8081:8080"

# Depois ajuste SERVER_URL no .env:
SERVER_URL=http://localhost:8081
```

### Problema 7: Redis Connection Error

**Sintoma:**
```
Error connecting to Redis
```

**Solução:**

```bash
# 1. Verificar se Redis está rodando
docker-compose ps redis

# 2. Verificar logs do Redis
docker-compose logs redis

# 3. Testar conexão manual
docker exec -it evolution_redis redis-cli ping
# Deve retornar: PONG

# 4. Se não responder, reiniciar Redis
docker-compose restart redis

# 5. Verificar rede Docker
docker network inspect evolution-net
```

### Problema 8: Manager Web não carrega

**Sintoma:**
```
Página em branco ao acessar http://localhost:8080/manager
```

**Solução:**

```bash
# 1. Verificar se a API está respondendo
curl http://localhost:8080

# 2. Limpar cache do navegador (Ctrl+Shift+R)

# 3. Verificar logs da API
docker-compose logs -f api | grep manager

# 4. Acessar diretamente pela API
curl http://localhost:8080/manager

# 5. Verificar CORS no .env
CORS_ORIGIN=*
CORS_CREDENTIALS=true
```

### Problema 9: SSL/TLS errors na conexão com PostgreSQL

**Sintoma:**
```
Error: SSL connection required
```

**Solução:**

```bash
# Adicione parâmetros SSL na connection string:

# Opção 1: Desabilitar SSL (apenas desenvolvimento local)
DATABASE_CONNECTION_URI=postgresql://user:pass@host:5432/db?schema=evolution_api&sslmode=disable

# Opção 2: Exigir SSL (produção)
DATABASE_CONNECTION_URI=postgresql://user:pass@host:5432/db?schema=evolution_api&sslmode=require

# Opção 3: SSL com certificado
DATABASE_CONNECTION_URI=postgresql://user:pass@host:5432/db?schema=evolution_api&sslmode=require&sslcert=/path/to/cert
```

### Problema 10: Volumes com dados corrompidos

**Sintoma:**
```
Comportamento estranho, dados não persistem
```

**Solução:**

```bash
# 1. Parar containers
docker-compose down

# 2. Remover volumes
docker volume rm evolution-api_evolution_instances
docker volume rm evolution-api_evolution_redis

# 3. Recriar tudo
docker-compose up -d

# 4. Aguardar inicialização
sleep 15
docker-compose ps
```

---

## Checklist de Configuração

Use este checklist para garantir que tudo está configurado corretamente:

### ✅ Pré-instalação

- [ ] Docker instalado e rodando
- [ ] Docker Compose instalado
- [ ] PostgreSQL externo acessível
- [ ] Database criado no PostgreSQL
- [ ] Porta 8080 disponível
- [ ] Connection string testada e validada

### ✅ Arquivos de Configuração

- [ ] `docker-compose.yaml` com frontend e postgres comentados
- [ ] `.env` criado com connection string real
- [ ] `AUTHENTICATION_API_KEY` definida
- [ ] `SERVER_URL` configurada corretamente
- [ ] `CACHE_REDIS_ENABLED=true`

### ✅ Containers

- [ ] Apenas 2 containers rodando (api e redis)
- [ ] Container `evolution_api` com status "Up"
- [ ] Container `evolution_redis` com status "Up"
- [ ] Sem containers com status "Restarting"

### ✅ Conexões

- [ ] API responde em http://localhost:8080
- [ ] Manager acessível em http://localhost:8080/manager
- [ ] Logs da API mostram "Repository:Prisma - ON"
- [ ] Logs da API mostram "redis ready"
- [ ] Sem erros de conexão nos logs

### ✅ Funcionalidade

- [ ] Possível criar instância via API
- [ ] Manager web carrega corretamente
- [ ] QR Code é gerado
- [ ] Dados persistem no banco externo

---

## Diferenças desta Instalação vs Instalação Completa

| Aspecto | Esta Instalação (Simplificada) | Instalação Completa |
|---------|-------------------------------|---------------------|
| **Frontend** | ❌ Não usa | ✅ Container separado nginx |
| **Acesso Web** | ✅ Manager na porta 8080 | ✅ Frontend na porta 3000 |
| **PostgreSQL** | ❌ Banco externo | ✅ Container Docker |
| **Redis** | ✅ Container Docker | ✅ Container Docker |
| **Containers** | 2 containers | 4 containers |
| **Uso de RAM** | ~500MB | ~1.5GB |
| **Complexidade** | Baixa | Média |
| **Backup DB** | Você gerencia | Precisa backup volume |
| **Ideal para** | Produção leve, dev | Ambiente isolado |

---

## Vantagens desta Configuração

### 🚀 Performance
- Menos containers = menos overhead
- Conexão direta com banco (sem proxy)
- Redis local para cache rápido

### 💰 Economia de Recursos
- ~500MB de RAM (vs ~1.5GB completa)
- Menos volumes Docker
- Menos processos em background

### 🔧 Flexibilidade
- Use seu banco PostgreSQL existente
- Compartilhe banco com outras apps
- Controle total sobre backup e replicação
- Facilita migração entre ambientes

### 🛡️ Segurança
- Banco de dados isolado e gerenciado por você
- Controle fino de permissões no PostgreSQL
- Fácil configuração de SSL/TLS
- Logs centralizados do banco

### 📊 Escalabilidade
- Escale API e banco independentemente
- Use serviços de banco gerenciados (RDS, Cloud SQL)
- Adicione réplicas do banco facilmente
- Load balancer apenas na API

---

## Próximos Passos

Agora que a Evolution API está rodando, você pode:

1. **Criar sua primeira instância WhatsApp**
   ```bash
   curl -X POST http://localhost:8080/instance/create \
     -H "apikey: 429683C4C977415CAAFCCE10F7D57E11" \
     -H "Content-Type: application/json" \
     -d '{"instanceName": "teste", "qrcode": true}'
   ```

2. **Acessar o Manager Web**
   - Abra: http://localhost:8080/manager
   - Configure instâncias visualmente

3. **Configurar webhooks** para receber eventos de mensagens

4. **Integrar com chatbots** (Typebot, Chatwoot, OpenAI, etc)

5. **Configurar storage S3/MinIO** para armazenar mídias

6. **Habilitar filas de mensagens** (RabbitMQ, SQS, Kafka)

**Documentação oficial:** https://doc.evolution-api.com

---

## Segurança em Produção

⚠️ **Antes de colocar em produção:**

### 1. Altere a API Key
```bash
# Gere uma nova chave aleatória
openssl rand -hex 32

# Atualize no .env
AUTHENTICATION_API_KEY=sua_nova_chave_super_segura_aqui
```

### 2. Configure HTTPS
```bash
# Use um reverse proxy (Nginx, Traefik, Caddy)
# Exemplo básico com Nginx:

server {
    listen 443 ssl http2;
    server_name seu-dominio.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 3. Proteja o PostgreSQL
```bash
# Use senha forte
# Configure pg_hba.conf para permitir apenas IPs conhecidos
# Habilite SSL/TLS na conexão
DATABASE_CONNECTION_URI=postgresql://user:pass@host:5432/db?sslmode=require
```

### 4. Configure Redis com senha
```yaml
# docker-compose.yaml
redis:
  command: redis-server --requirepass sua_senha_redis_forte

# .env
CACHE_REDIS_URI=redis://:sua_senha_redis_forte@evolution-redis:6379/6
```

### 5. Limite Exposição de Portas
```yaml
# docker-compose.yaml - use apenas localhost
ports:
  - "127.0.0.1:8080:8080"  # ✅ Apenas localhost

# Não use:
  - "8080:8080"  # ❌ Expõe para toda a rede
```

### 6. Configure Firewall
```bash
# Ubuntu/Debian com ufw
sudo ufw enable
sudo ufw allow from SEU_IP_SEGURO to any port 8080
sudo ufw allow 22  # SSH
sudo ufw allow 443  # HTTPS (se usar reverse proxy)
```

### 7. Habilite Logs de Auditoria
```bash
# .env
LOG_LEVEL=ERROR,WARN,INFO,LOG,WEBHOOKS

# Configure rotação de logs no Docker
# docker-compose.yaml
services:
  api:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### 8. Backup Regular
```bash
# Backup do PostgreSQL (seu banco externo)
# Configure cron job:
0 2 * * * pg_dump -U postgres evolution_db > /backup/evolution_$(date +\%Y\%m\%d).sql

# Backup dos volumes Docker
docker run --rm \
  -v evolution-api_evolution_instances:/data \
  -v $(pwd)/backup:/backup \
  ubuntu tar czf /backup/instances-$(date +\%Y\%m\%d).tar.gz /data
```

### 9. Monitoramento
```bash
# Configure health checks
# docker-compose.yaml
services:
  api:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

### 10. Rate Limiting
Configure rate limiting no reverse proxy (Nginx):
```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://127.0.0.1:8080;
    }
}
```

---

## Suporte e Recursos

- **Documentação oficial:** https://doc.evolution-api.com
- **GitHub:** https://github.com/EvolutionAPI/evolution-api
- **Discord/Comunidade:** Verificar no repositório oficial

---

## Resumo da Instalação

```bash
# 1. Tenha PostgreSQL externo rodando
# 2. Configure .env com connection string
# 3. Suba os containers
docker-compose up -d

# 4. Verifique status
docker-compose ps

# 5. Teste a API
curl http://localhost:8080

# 6. Acesse o Manager
# Navegador: http://localhost:8080/manager
```

**Containers ativos:** 2 (evolution_api + evolution_redis)
**Porta exposta:** 8080 (API + Manager)
**Banco de dados:** PostgreSQL externo (seu)
**Frontend:** Manager integrado na porta 8080

---

**Documento criado em:** 2026-04-13
**Versão da Evolution API:** 2.3.7
**Configuração:** Simplificada (API + Redis + DB Externo)
**Testado em:** macOS (Darwin 23.5.0)
