# Contribuindo / Contributing

Obrigado pelo interesse em contribuir com o **RADAR 2.0**, plataforma open source para a saúde pública de Minas Gerais (SUS).
Thank you for your interest in contributing to **RADAR 2.0**, an open-source platform for public health in Minas Gerais, Brazil (SUS).

## Configuração local / Local setup

Requisitos / Requirements: Node.js + npm. Para o banco local, Docker (Docker Desktop) ativo / for the local database, Docker (Docker Desktop) running.

```bash
npm install
cp .env.example .env   # preencha VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY / fill in these values
npm run dev
```

Validação / Validation:

```bash
npm run lint
npm run test:run
npm run build
```

Banco local via Supabase CLI / Local database via Supabase CLI:

```bash
npm run db:start
npm run db:reset   # comando padrão para criar/recriar o banco local / default command to create or recreate the local database
npm run db:stop
```

`supabase/migrations/` é a fonte autoritativa de schema / is the authoritative schema source.

Backend próprio em transição / Transitional backend:

```bash
cd apps/api
npm install
npm run dev
```

## Fluxo de branches e PRs / Branch and PR flow

1. Crie uma branch curta por objetivo a partir de `main` / Create a short-lived branch per objective from `main`.
2. Abra um Pull Request pequeno e rastreável / Open a small, traceable Pull Request.
3. O review é obrigatório / Review is required.
4. O CI (`lint`, `test:run`, `build`) deve estar verde antes do merge / CI must be green before merge.

Veja também / See also: [`docs/development-governance.md`](docs/development-governance.md).

## Estilo de commits / Commit style

Use [Conventional Commits](https://www.conventionalcommits.org/), por exemplo / for example:

- `feat: adicionar filtro por regional`
- `fix: corrigir carregamento de ações`
- `docs: atualizar guia de contribuição`
- `chore: remover arquivos de log`

## Padrões de código / Code standards

- TypeScript, com lint via ESLint (`npm run lint`).
- Serviços por domínio em `src/services/`; hooks por caso de uso em `src/hooks/`; componentes por feature em `src/features/`.
- Evite lógica de domínio dentro de componentes grandes / Avoid domain logic inside large components.
- Evite acesso direto ao provider fora de `src/services/platformClient.ts` e dos serviços / Avoid direct provider access outside `platformClient` and services.
- Justifique toda nova dependência externa / Justify every new external dependency.
- Nunca comite segredos ou arquivos `.env` / Never commit secrets or `.env` files.

## Segurança / Security

Para relatar vulnerabilidades, veja [SECURITY.md](SECURITY.md). Não abra issues públicas para falhas de segurança.
To report vulnerabilities, see [SECURITY.md](SECURITY.md). Do not open public issues for security problems.

## Licença / License

Ao contribuir, você concorda que sua contribuição será licenciada sob a [licença MIT](LICENSE).
By contributing, you agree that your contribution will be licensed under the [MIT License](LICENSE).
