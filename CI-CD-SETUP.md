# Guia de Configuração - CI/CD Evolution API

Pipeline simples de CI/CD para fazer build da imagem Docker e deploy no Portainer.

## O que o CI/CD faz

Quando você faz `git push` na branch `main`:

1. **Testa** o código (`npm test`)
2. **Faz build** da imagem Docker
3. **Publica** no GitHub Container Registry (ghcr.io)
4. **Chama webhook** do Portainer para atualizar a stack

---

## Configuração Rápida

### 1. Configurar GitHub

#### Habilitar permissões do workflow

1. Vá em **Settings** do repositório
2. **Actions** → **General**
3. Em **Workflow permissions**:
   - ✅ Selecione **Read and write permissions**
   - Salve

#### Adicionar secret do Portainer

1. Vá em **Settings** → **Secrets and variables** → **Actions**
2. Clique em **New repository secret**
3. Nome: `PORTAINER_WEBHOOK_URL`
4. Valor: `https://seu-portainer.com/api/webhooks/abc123`
5. Salve

---

### 2. Configurar Portainer

#### Criar Stack

1. No Portainer, vá em **Stacks** → **Add stack**
2. Nome: `evolution-api`
3. Use este docker-compose.yml:

```yaml
version: "3.8"

services:
  api:
    # A imagem será atualizada automaticamente pelo webhook
    image: ghcr.io/SEU_USUARIO/SEU_REPO:latest
    container_name: evolution_api
    restart: always
    depends_on:
      - redis
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - evolution_instances:/evolution/instances
    networks:
      - evolution-net
    environment:
      - SERVER_URL=http://localhost:8080
      - DATABASE_PROVIDER=postgresql
      - DATABASE_CONNECTION_URI=postgresql://user:pass@host:5432/db?schema=evolution_api
      - CACHE_REDIS_ENABLED=true
      - CACHE_REDIS_URI=redis://evolution-redis:6379/6
      - AUTHENTICATION_API_KEY=sua_chave_aqui

  redis:
    image: redis:latest
    container_name: evolution_redis
    restart: always
    command: redis-server --port 6379 --appendonly yes
    volumes:
      - evolution_redis:/data
    networks:
      evolution-net:
        aliases:
          - evolution-redis
    expose:
      - "6379"

volumes:
  evolution_instances:
  evolution_redis:

networks:
  evolution-net:
    name: evolution-net
    driver: bridge
```

4. Clique em **Deploy the stack**

#### Configurar Webhook

1. Na stack criada, vá em **Stack details**
2. Role até a seção **Webhooks**
3. Clique em **Add webhook**
4. Copie a URL gerada (ex: `https://portainer.exemplo.com/api/webhooks/abc123`)
5. Cole essa URL no secret `PORTAINER_WEBHOOK_URL` do GitHub

---

## Como Usar

### Push Normal

```bash
# Faça suas alterações
git add .
git commit -m "feat: nova funcionalidade"
git push origin main
```

**O que acontece automaticamente:**
1. ✅ GitHub executa os testes
2. 🐳 Faz build da imagem Docker
3. 📦 Publica no GitHub Container Registry
4. 🚀 Portainer recebe webhook e atualiza a stack

### Ver o Build

1. Vá em **Actions** no repositório do GitHub
2. Clique no workflow em execução
3. Veja os logs de cada job (test, build, deploy)

---

## Tags Geradas

Cada build gera 2 tags:

```bash
# Tag 'latest' - sempre aponta para o último build
ghcr.io/seu-usuario/seu-repo:latest

# Tag com SHA do commit - útil para rollback
ghcr.io/seu-usuario/seu-repo:abc1234567890
```

---

## Usar a Imagem Localmente

```bash
# Pull da imagem
docker pull ghcr.io/seu-usuario/seu-repo:latest

# Rodar localmente
docker run -it --rm \
  -p 8080:8080 \
  -e DATABASE_CONNECTION_URI=postgresql://... \
  -e AUTHENTICATION_API_KEY=sua_chave \
  ghcr.io/seu-usuario/seu-repo:latest
```

---

## Tornar a Imagem Pública

Por padrão, a imagem é privada. Para torná-la pública:

1. Após o primeiro build, vá no seu perfil/organização do GitHub
2. Clique em **Packages**
3. Clique na imagem `seu-repo`
4. **Package settings** → **Change visibility** → **Public**
5. Confirme

---

## Troubleshooting

### Build falha com erro de permissão

**Erro:**
```
denied: permission_denied
```

**Solução:**
- Settings → Actions → General → Workflow permissions
- Selecione "Read and write permissions"

### Portainer não atualiza

**Problema:** Build completa mas Portainer não atualiza

**Soluções:**

1. **Teste o webhook manualmente:**
   ```bash
   curl -X POST "https://seu-portainer.com/api/webhooks/abc123"
   ```

2. **Verifique se a URL está correta no GitHub:**
   - Settings → Secrets → PORTAINER_WEBHOOK_URL

3. **Recrie o webhook no Portainer:**
   - Delete o webhook antigo
   - Crie um novo
   - Atualize o secret no GitHub

### Imagem não aparece no GitHub Packages

**Problema:** Build completa mas imagem não aparece

**Solução:**
1. Verifique as permissões do workflow (Read and write)
2. Aguarde alguns minutos (pode demorar)
3. Recarregue a página de Packages

---

## Estrutura do Workflow

```yaml
test → build → deploy
  ↓      ↓       ↓
 npm  Docker  Webhook
 test  build  Portainer
```

**3 jobs simples:**
1. **test** - Executa `npm test`
2. **build** - Build Docker e push para ghcr.io
3. **deploy** - Chama webhook do Portainer

---

## Checklist de Configuração

- [ ] Habilitar "Read and write permissions" no GitHub Actions
- [ ] Criar secret `PORTAINER_WEBHOOK_URL` no GitHub
- [ ] Criar stack no Portainer com o docker-compose.yml
- [ ] Configurar webhook na stack do Portainer
- [ ] Fazer primeiro push na branch main
- [ ] Verificar build em GitHub Actions
- [ ] Verificar stack atualizada no Portainer
- [ ] (Opcional) Tornar imagem pública no GitHub Packages

---

## Resumo

```bash
# 1. Configure uma vez
GitHub Settings → Actions → Permissions ✅
GitHub Settings → Secrets → PORTAINER_WEBHOOK_URL ✅
Portainer → Stack → Webhook ✅

# 2. Use normalmente
git commit -m "feat: algo novo"
git push origin main

# 3. Aguarde (2-5 minutos)
GitHub Actions → Build completo ✅
Portainer → Stack atualizada ✅
```

Pronto! 🚀
