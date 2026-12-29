# GUARD Painel

**Gestão e inteligência operacional para negócios que vendem em marketplaces.**

O GUARD Painel é uma aplicação web full-stack que centraliza indicadores de operação, vendas e desempenho de lojas conectadas à **Shopee**, ao **Mercado Livre** e ao **TikTok Shop**. A proposta é transformar dados de diferentes canais em uma visão única para acompanhar pedidos, produtos, faturamento, custos e resultados.

> **Integridade dos dados:** o sistema não preenche o painel com números demonstrativos. Os indicadores dependem de dados efetivamente importados das contas conectadas. Quando não há dados disponíveis, a interface deve informar essa condição em vez de simular resultados.

## Aplicação

- **Painel web:** https://guard-painel-moraes-corp.vercel.app
- **API:** https://guard-painel-api-moraes-corp.vercel.app

O frontend utiliza o caminho `/api`; a configuração de produção encaminha as requisições para a API.

## Funcionalidades

- Dashboard consolidado e visão individual por marketplace.
- Filtros por período e canal de venda.
- Acompanhamento de faturamento, pedidos e produtos.
- Gestão de custos e análise de rentabilidade.
- Curva ABC de produtos.
- Visão financeira e consulta de conciliação.
- Área de publicidade preparada para dados importados de campanhas.
- Cadastro e gestão de usuários, com controle de acesso por função e permissões de página.
- Conexão OAuth com marketplaces, consulta de status e sincronização manual.
- Histórico de sincronizações e registro de auditoria.

### Integrações

| Canal | Autorização | Importação |
| --- | --- | --- |
| Shopee | Open Platform | Produtos e pedidos |
| Mercado Livre | OAuth 2.0 com PKCE S256 | Produtos e pedidos |
| TikTok Shop | OAuth da plataforma | Produtos e pedidos |

A disponibilidade de recursos e dados depende das permissões aprovadas para cada aplicativo, das APIs dos provedores e da autorização da loja. A integração de anúncios requer acesso adicional às APIs de Ads; a tela não representa uma integração de publicidade concluída.

## Stack

### Frontend
- React 18 e TypeScript
- Vite
- React Router
- Recharts
- Lucide React
- CSS próprio e componentes reutilizáveis

### Backend
- Node.js e TypeScript
- Express 5
- Prisma ORM
- PostgreSQL
- Zod para validação
- JWT, cookies HttpOnly e bcryptjs
- AES-256-GCM para criptografia de credenciais e tokens

### Infraestrutura
- Vercel para frontend e API
- Neon/PostgreSQL para persistência

## Arquitetura do repositório

```text
guard-painel/
├── backend/
│   ├── prisma/          # Schema e estrutura de dados
│   ├── src/
│   │   ├── lib/         # Prisma e utilitários
│   │   ├── middleware/  # Autenticação e autorização
│   │   ├── routes/      # Endpoints HTTP
│   │   ├── services/    # Integrações e regras de negócio
│   │   └── types/       # Tipos compartilhados do backend
│   └── tests/           # Testes automatizados
└── frontend/
    └── src/
        ├── api/         # Cliente HTTP
        ├── components/  # Componentes reutilizáveis
        ├── pages/       # Páginas da aplicação
        ├── context/     # Contextos da interface
        ├── types/       # Tipos do frontend
        └── utils/       # Formatação e helpers
```

## Executar localmente

### Requisitos
- Node.js compatível com as versões de TypeScript, Vite e Prisma declaradas nos pacotes.
- npm.
- Uma instância PostgreSQL acessível.

### 1. Configurar o backend

```bash
cd backend
npm install
cp .env.example .env
```

Edite o arquivo `.env` e configure, no mínimo:

- `DATABASE_URL`: conexão PostgreSQL.
- `SESSION_SECRET`: segredo longo e aleatório para assinar sessões.
- `CREDENTIALS_ENCRYPTION_KEY`: segredo forte usado para derivar a chave de criptografia.
- `ADMIN_EMAIL` e `ADMIN_PASSWORD`.
- `SECONDARY_USER_EMAIL` e `SECONDARY_USER_PASSWORD`.

Para preparar o banco e executar a inicialização prevista pelo projeto:

```bash
npm run db:setup
```

Inicie a API:

```bash
npm run dev
```

Por padrão, a API local utiliza a porta `4000`.

### 2. Configurar o frontend

Em outro terminal:

```bash
cd frontend
npm install
npm run dev
```

O Vite inicia a interface localmente. O proxy de desenvolvimento e as variáveis de ambiente devem apontar as chamadas `/api` para o backend local, conforme a configuração do frontend.

## Variáveis de ambiente

As variáveis e exemplos estão documentados em [backend/.env.example](backend/.env.example).

Nunca versione arquivos `.env`, tokens OAuth, chaves privadas, senhas ou credenciais reais. Use os ambientes secretos da plataforma de hospedagem em produção. As credenciais cadastradas pela tela de integrações são armazenadas criptografadas no banco.

## Testes e build

Backend:

```bash
cd backend
npm test
npm run build
```

Frontend:

```bash
cd frontend
npm run build
```

Os testes automatizados usam respostas simuladas e ambiente isolado. Eles não substituem testes de autorização e sincronização com contas reais dos marketplaces.

## Produção e OAuth

A implantação atual utiliza os domínios listados na seção Aplicação. Para os callbacks OAuth, configure `FRONTEND_URL` e `BACKEND_PUBLIC_URL` de acordo com a origem pública efetivamente utilizada pelo fluxo. Cadastre nos painéis de desenvolvedor dos marketplaces a URI de callback exibida pela aplicação, sem alterar caracteres, protocolo ou caminho.

No Mercado Livre, o callback utiliza PKCE S256 e validação de `state`. Após conectar uma loja, utilize a opção **Verificar conexão** e depois **Sincronizar** para importar dados.

Não execute `db:setup` contra um banco de produção já utilizado sem revisar previamente o impacto: o comando inclui `prisma db push` e a rotina de seed.

## Limitações conhecidas

- A sincronização é iniciada manualmente pela interface.
- Não há processamento em fila nem webhooks de atualização automática nesta versão.
- Importações grandes podem exigir execução em etapas para respeitar limites de tempo e APIs externas.
- A página de publicidade depende de uma integração adicional de Ads e permanece sem dados quando não há importação.
- O sistema suporta uma conta conectada por marketplace em cada empresa.
- A qualidade e a cobertura dos indicadores dependem dos campos que cada marketplace disponibiliza.

## Direção do produto

A evolução do GUARD prioriza confiabilidade dos dados, segurança, conciliação financeira, sincronização resiliente e uma experiência consistente em desktop e dispositivos móveis.

---

Desenvolvido como uma aplicação full-stack com foco em engenharia de software, integração de APIs e inteligência operacional para e-commerce.
