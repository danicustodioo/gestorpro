# GestorPro — Memória do Projeto

> Este arquivo é a memória permanente do projeto. O Claude lê ele no início de
> cada sessão. Atualize-o sempre que algo importante mudar.

## Idioma de trabalho
- **Sempre responder e documentar em português (pt-BR).** A Daniela trabalha em português.
- Mensagens, comentários de commit e explicações: em português.

## O que é o app
GestorPro é um painel (React + Vite) de gestão para dois negócios de contabilidade:
- **Record Assessoria Contábil** (`record`) — azul `#2a4a8a` / dourado `#c9a96e`. "Assessoria Contábil · 43 anos".
- **Veritas Hub** (`veritas`) — dourado `#c9a96e` / `#8f775f`. "BPO Financeiro · Segurança e Clareza".

Tudo roda no navegador e guarda os dados em `localStorage` (sem backend por enquanto).

### Usuários (login local, senha de teste `1234`)
- `daniela` — admin, acesso a `record` + `veritas`.
- `marcus` — sócio, acesso só a `record`.

### Principais áreas / funcionalidades
- **Onboarding de clientes** com etapas (`STAGES`): documentação, Sistema Domínio,
  Zappy Contábil, reuniões (1º mês, trimestral, semestral), jantar e kit de boas-vindas.
- **Checklists de documentos** por tipo de cliente:
  - `DOCS_TRANSFER` — transferência de contabilidade.
  - `DOCS_CONSTITUTION` — abertura/constituição de empresa.
- **BPO Financeiro** (`BPO_SUGESTOES`) — rotinas diárias/semanais/mensais
  (saldo, lançamentos, contas a pagar/receber, PIX, ISS, INSS, FGTS, DAS,
  conciliação, folha, DRE, relatórios, inadimplência) com categorias e cores.
- **Agenda** integrada ao Google Calendar (abre `calendar.google.com` com evento pré-preenchido).
- **Regimes tributários**: MEI, Simples Nacional, Lucro Presumido, Lucro Real, Imune/Isenta.

## Estrutura do código
- `index.html` — HTML base (tema escuro, `#080810`).
- `src/main.jsx` — ponto de entrada React.
- `src/App.jsx` — **app inteiro em um único arquivo** (~89 KB): configuração,
  utils, componentes de logo (SVG) e o componente raiz `App`.
- `package.json` / `vite.config.js` — Vite + plugin React.

### Comandos
- `npm install` — instala dependências.
- `npm run dev` — ambiente de desenvolvimento.
- `npm run build` — build de produção.
- `npm run preview` — pré-visualiza o build.

## Git
- Branch de trabalho: `claude/compassionate-mendel-eeym3e`.
- Repositório: `danicustodioo/gestorpro`.

## Design / "Órbita"
- A Daniela compartilhou um design do Claude Design chamado **`Órbita.html`**.
  O link precisa de login da conta Claude e **não abre nesta sessão em nuvem**.
  Para usar esse design aqui, ela precisa: enviar o arquivo direto no chat, ou usar
  o botão **"Send to Claude Code Web"** no Claude Design. (A definir o que fazer com ele.)

## Pendências / próximos passos
- (a preencher conforme combinarmos)
