# Audifort Site — audifort.sevendeals.store

Landing page para campanha Google Ads — produto Audifort (hearing support supplement).

## Setup GitHub → Hostinger Auto-Deploy

### 1. Criar repositório no GitHub
- Acesse github.com com a conta `solcastroo@gmail.com`
- Crie um repositório chamado `audifort-site`
- Faça upload de todos os arquivos desta pasta

### 2. Adicionar Secrets no GitHub
No repositório → **Settings → Secrets and variables → Actions → New repository secret**

Adicione estes 3 secrets:

| Name | Value |
|------|-------|
| `FTP_HOST` | Host FTP do Hostinger (ex: ftp.sevendeals.store) |
| `FTP_USER` | Usuário FTP do Hostinger |
| `FTP_PASS` | Senha FTP do Hostinger |

### 3. Como funciona
Toda vez que qualquer agente (ou você) fizer **git push** para a branch `main`:
- GitHub Actions executa automaticamente
- Envia todos os arquivos para o Hostinger via FTP
- Site atualizado em ~60 segundos

## Estrutura de arquivos
```
audifort-site/
├── index.html          ← Landing page principal
├── privacy.html        ← Política de privacidade (criar)
├── terms.html          ← Termos de uso (criar)
└── .github/
    └── workflows/
        └── deploy.yml  ← Auto-deploy no push
```

## Para os agentes Claude
Com este repo configurado, qualquer agente pode:
- Editar index.html diretamente
- Adicionar Meta Pixel / Google Tag Manager
- Trocar links de afiliado
- Criar novas páginas
- Fazer commit + push → site atualiza automaticamente
