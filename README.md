# Next Slack Jira

![GitHub repo size](https://img.shields.io/github/repo-size/lucasgfabris/next-slack-jira?style=for-the-badge)
![GitHub language count](https://img.shields.io/github/languages/count/lucasgfabris/next-slack-jira?style=for-the-badge)

> Integracao entre Slack e Jira para criar tickets atraves do comando /criar-ticket. Abre um modal interativo para preencher os dados e cria automaticamente o ticket no Jira.

<img src="imagem.png" alt="Slack to Jira">

## Pre-requisitos

Antes de comecar, verifique se voce atendeu aos seguintes requisitos:

- Node.js 18 ou superior
- App configurado no [Slack API](https://api.slack.com/apps)
- API Token do [Atlassian](https://id.atlassian.com/manage-profile/security/api-tokens)
- Projeto no Jira com permissao para criar tickets

## Instalando

Para instalar o Next Slack Jira, siga estas etapas:

```bash
git clone https://github.com/lucasgfabris/next-slack-jira.git
cd next-slack-jira
npm install
cp env.example .env.local
```

### Configurando variaveis de ambiente

Edite o arquivo `.env.local`:

```env
# Slack
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_SIGNING_SECRET=your-signing-secret
SLACK_APP_TOKEN=xapp-your-app-token

# Jira
JIRA_BASE_URL=https://your-domain.atlassian.net
JIRA_EMAIL=your-email@domain.com
JIRA_API_TOKEN=your-api-token
JIRA_PROJECT_KEY=PROJ
JIRA_ASSIGNEE_EMAIL=assignee@domain.com
```

### Configurando o Slack

1. Crie um app no [Slack API](https://api.slack.com/apps)
2. Configure as permissoes: `commands`, `chat:write`
3. Ative "Interactivity & Shortcuts" com URL: `https://your-domain/api/slack/interactions`
4. Configure o comando `/criar-ticket` com URL: `https://your-domain/api/slack/command`

### Configurando o Jira

1. Gere um API Token no [Atlassian Account](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Configure o projeto e chave do projeto

## Usando

Para usar o Next Slack Jira, siga estas etapas:

### Desenvolvimento

```bash
npm run dev
```

### Producao

```bash
npm run build
npm start
```

### Fluxo de uso

1. Digite `/criar-ticket` no Slack
2. Preencha o modal com titulo, descricao, tipo e prioridade
3. Clique em "Criar Ticket"
4. Receba confirmacao com link para o ticket no Jira

### Campos do Modal

| Campo | Obrigatorio | Opcoes |
|-------|-------------|--------|
| Titulo | Sim | Texto livre |
| Descricao | Sim | Texto livre |
| Tipo de Issue | Nao | Solicitacao, Bug, Incidente |
| Prioridade | Nao | Lowest, Low, Medium, High, Highest |

## Deploy no Vercel

1. Conecte seu repositorio GitHub ao Vercel
2. Configure as variaveis de ambiente no painel
3. Deploy automatico sera realizado a cada push

## Endpoints

| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| GET | / | Pagina inicial |
| GET | /api/health | Health check |
| POST | /api/slack/command | Recebe comandos do Slack |
| POST | /api/slack/interactions | Recebe interacoes (modais) |

## Tecnologias

| Categoria | Tecnologias |
|-----------|-------------|
| Framework | Next.js 15 |
| Linguagem | TypeScript |
| APIs | Slack Web API, Jira REST API v3 |
| HTTP | Axios |
| Validacao | Zod |
| Deploy | Vercel |

## Estrutura do Projeto

```
src/
├── lib/
│   ├── jira.ts      # Cliente Jira
│   └── slack.ts     # Utilitarios Slack
├── pages/
│   ├── api/
│   │   ├── health.ts
│   │   └── slack/
│   │       ├── command.ts      # Endpoint para comandos
│   │       └── interactions.ts # Endpoint para modais
│   └── index.tsx
└── types/
    └── index.ts     # Tipos TypeScript
```

## Troubleshooting

| Problema | Solucao |
|----------|---------|
| Modal nao abre | Verifique se Interactivity esta habilitado e a URL esta correta |
| Ticket nao e criado | Verifique credenciais do Jira e permissoes |
| Erro de validacao | Preencha titulo e descricao obrigatorios |

## Contribuindo

Para contribuir com Next Slack Jira, siga estas etapas:

1. Bifurque este repositorio.
2. Crie um branch: `git checkout -b <nome_branch>`.
3. Faca suas alteracoes e confirme-as: `git commit -m '<mensagem_commit>'`
4. Envie para o branch original: `git push origin <nome_branch>`
5. Crie a solicitacao de pull.

## Licenca

Esse projeto esta sob licenca MIT.
