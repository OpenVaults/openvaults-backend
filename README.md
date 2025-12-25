# OpenVaults Backend

> API backend para Swap e Marketplace da plataforma OpenVaults.

## 🎯 Sobre

OpenVaults Backend é a API REST construída com **NestJS** que fornece serviços para:

- 🔄 **Swap Integration** (agregação de preços, cache de quotes)
- 🛒 **Marketplace** (indexação de eventos, API de produtos, sistema de reputação)
- 📊 **Portfolio Tracking** (agregação de dados multi-chain)

## 🚀 Tecnologias

- **Framework:** NestJS
- **Language:** TypeScript
- **Database:** PostgreSQL (Supabase/RDS)
- **Cache:** Redis (ElastiCache)
- **Queue:** BullMQ (Redis-based)
- **Blockchain:** Viem, ethers.js
- **APIs:** 1inch, Jupiter (Solana), Moralis/Covalent
- **Validation:** Zod

## 📦 Instalação

```bash
# Instalar dependências
npm install

# Executar em desenvolvimento
npm run start:dev

# Executar em produção
npm run start:prod

# Executar testes
npm run test
npm run test:e2e
```

## 🏗️ Estrutura do Projeto

```
openvaults-backend/
├── src/
│   ├── routes/            # API routes
│   │   ├── swap.ts
│   │   ├── marketplace.ts
│   │   └── portfolio.ts
│   ├── services/          # Business logic
│   │   ├── swap/
│   │   ├── marketplace/
│   │   └── indexer/
│   ├── models/            # Database models (Prisma)
│   ├── utils/
│   └── config/
├── prisma/                # Prisma schema
└── tests/
```

## 🔧 Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
INFURA_API_KEY=...
ALCHEMY_API_KEY=...
ONEINCH_API_KEY=...
```

## 📡 Endpoints Principais

### Swap
- `GET /swap/quote` - Obter cotação de swap
- `POST /swap/execute` - Executar swap

### Marketplace
- `GET /marketplace/products` - Listar produtos
- `POST /marketplace/products` - Criar produto
- `GET /marketplace/products/:id` - Detalhes do produto

### Portfolio
- `GET /portfolio/:address` - Obter portfólio de endereço

## 📜 Licença

Este projeto está licenciado sob a **Elastic License 2.0 (ELv2)**. Veja [LICENSE-ELv2.md](./LICENSE-ELv2.md) para mais detalhes.

> **Nota:** Este repositório pode ser mantido como **privado** devido à lógica de negócio sensível (swap aggregation, marketplace indexing). Se mantido público, a licença ELv2 protege contra uso competitivo direto.

## 📚 Documentação

Para mais informações sobre o projeto OpenVaults, consulte a [documentação principal](../docs/INITIAL.md).
