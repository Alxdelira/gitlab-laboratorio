

````markdown
# 🚀 GitLab CE com Docker (Instalação Simplificada)

Este guia documenta a instalação de uma instância **GitLab Community Edition (CE)** usando **Docker Compose**, com persistência de dados e suporte a SSH para `git clone`.

---

## 📦 Pré-requisitos

- **Docker** e **Docker Compose** instalados  
- Máquina com **≥ 4 GB RAM** (recomendado **8 GB**)  
- **≥ 2 vCPU**  
- (Opcional) Domínio válido apontado para o servidor para habilitar HTTPS automático via Let's Encrypt  

---

## 📂 Estrutura de pastas

Crie a estrutura básica:

```bash
mkdir -p ~/gitlab/{config,logs,data}
cd ~/gitlab
````

---

## ⚙️ Configuração de variáveis

Crie o arquivo `.env` em `~/gitlab`:

```env
# ---------- Ajuste aqui ----------
GITLAB_HOSTNAME=gitlab.local
EXTERNAL_URL=http://localhost
GITLAB_HTTP_PORT=8080
GITLAB_HTTPS_PORT=8443
GITLAB_SSH_PORT=2222
TZ=America/Porto_Velho

# (Opcional - SMTP)
# SMTP_ADDRESS=smtp.seudominio.com
# SMTP_PORT=587
# SMTP_USER=gitlab@seudominio.com
# SMTP_PASS=senha-super-secreta
# SMTP_DOMAIN=seudominio.com
# SMTP_FROM=gitlab@seudominio.com
```

---

## 📝 Arquivo `docker-compose.yml`

Salve o conteúdo abaixo em `~/gitlab/docker-compose.yml`:

```yaml
version: "3.8"

services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    hostname: ${GITLAB_HOSTNAME}
    restart: unless-stopped
    shm_size: "256m"
    environment:
      TZ: ${TZ}
      GITLAB_OMNIBUS_CONFIG: |
        external_url '${EXTERNAL_URL}'
        gitlab_rails['time_zone'] = '${TZ}'
        gitlab_rails['gitlab_shell_ssh_port'] = ${GITLAB_SSH_PORT}

        # --- SMTP (opcional) ---
        # gitlab_rails['smtp_enable'] = true
        # gitlab_rails['smtp_address'] = '${SMTP_ADDRESS}'
        # gitlab_rails['smtp_port'] = ${SMTP_PORT}
        # gitlab_rails['smtp_user_name'] = '${SMTP_USER}'
        # gitlab_rails['smtp_password'] = '${SMTP_PASS}'
        # gitlab_rails['smtp_domain'] = '${SMTP_DOMAIN}'
        # gitlab_rails['smtp_authentication'] = 'login'
        # gitlab_rails['smtp_enable_starttls_auto'] = true
        # gitlab_rails['gitlab_email_from'] = '${SMTP_FROM}'

        # --- Let's Encrypt (somente se usar https e DNS válido) ---
        # letsencrypt['enable'] = true
        # letsencrypt['contact_emails'] = ['${SMTP_FROM}']
        # nginx['redirect_http_to_https'] = true

    ports:
      - "${GITLAB_HTTP_PORT}:80"    # HTTP
      - "${GITLAB_HTTPS_PORT}:443"  # HTTPS
      - "${GITLAB_SSH_PORT}:22"     # SSH para git clone via SSH
    volumes:
      - ./config:/etc/gitlab
      - ./logs:/var/log/gitlab
      - ./data:/var/opt/gitlab

networks:
  default:
    name: gitlab-net
```

📌 **Dica**:
Se já usa as portas **80/443** no host, mantenha `8080/8443`.
Para produção com domínio real:

* use `80:80` e `443:443`
* ajuste `EXTERNAL_URL=https://gitlab.seudominio.com.br`

---

## ▶️ Subindo o stack

```bash
docker compose up -d
# acompanhar inicialização
docker compose logs -f
```

⏳ A configuração inicial leva alguns minutos, pois o GitLab prepara **NGINX, PostgreSQL, Redis e Rails**.

---

## 🔑 Primeiro acesso

* **URL:** conforme definido em `EXTERNAL_URL`

  * Exemplo: `http://localhost:8080`
* **Usuário padrão:** `root`
* **Senha inicial:** arquivo `~/gitlab/config/initial_root_password`

```bash
grep 'Password:' ./config/initial_root_password
```

⚠️ A senha expira em **24h**.
Troque logo após o login inicial.

---

## 🧪 Testes rápidos

### Teste HTTP

* Acesse a interface web e crie um grupo/projeto

### Teste SSH

1. Adicione sua chave pública no perfil do `root`
2. Teste a conexão:

   ```bash
   ssh -p 2222 git@localhost
   ```

   Deve retornar a mensagem do **GitLab shell**.

---

## 💾 Backup Manual

Crie backups regulares:

```bash
docker compose exec gitlab gitlab-backup create
```

Os arquivos ficam em `/var/opt/gitlab/backups` (mapeado em `./data`).
👉 Configure um **cron job** no host para automatizar.

---

## ✅ Checklist de Deploy

* [ ] Docker + Compose instalados
* [ ] Pastas criadas (`config`, `logs`, `data`)
* [ ] `.env` configurado
* [ ] `docker-compose.yml` salvo
* [ ] Contêiner iniciado sem erros
* [ ] Senha do root alterada
* [ ] Backup agendado

---

## 📜 Licença

Uso livre para estudo ou produção.
Baseado na imagem oficial [gitlab/gitlab-ce](https://hub.docker.com/r/gitlab/gitlab-ce).
