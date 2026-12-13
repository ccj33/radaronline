# Política de Segurança / Security Policy

## Versões suportadas / Supported versions

| Versão / Version | Suportada / Supported |
| --- | --- |
| `main` (RADAR 2.0) | ✅ |

Correções de segurança são aplicadas na branch `main`.
Security fixes are applied to the `main` branch.

## Como relatar uma vulnerabilidade / How to report a vulnerability

**Não abra uma issue pública para relatar vulnerabilidades.**
**Please do not open a public issue to report a vulnerability.**

Relate de forma privada pelo recurso de **Private vulnerability reporting** do GitHub neste repositório:

1. Acesse a aba [Security](https://github.com/ccj33/radaronline/security) do repositório.
2. Clique em **Report a vulnerability** (em *Advisories*) para abrir um GitHub Security Advisory privado.
3. Descreva o problema, os passos para reproduzir, o impacto esperado e, se possível, uma sugestão de correção.

Report privately using GitHub's **Private vulnerability reporting** for this repository: go to the [Security tab](https://github.com/ccj33/radaronline/security), click **Report a vulnerability**, and include a description, reproduction steps, expected impact, and, if possible, a suggested fix.

Link direto / Direct link: [Report a vulnerability](https://github.com/ccj33/radaronline/security/advisories/new)

Se o botão de relato privado não estiver disponível, abra uma issue pedindo um canal privado de contato, **sem** incluir detalhes da vulnerabilidade.
If private reporting is not available, open an issue asking for a private contact channel **without** including details of the vulnerability.

## Segredos / Secrets

- Nunca comite credenciais, chaves ou arquivos `.env`. Os arquivos `.env` estão no `.gitignore`.
- Use [`.env.example`](.env.example) como modelo e mantenha os valores reais apenas localmente ou nos secrets do ambiente de deploy.
- Never commit credentials, keys, or `.env` files. Use `.env.example` as a template and keep real values only locally or in deployment secrets.

Se um segredo for exposto, revogue/rotacione-o imediatamente e relate o ocorrido pelo canal privado acima.
If a secret is exposed, revoke/rotate it immediately and report it through the private channel above.

## Mais informações / More information

- [`docs/security-model.md`](docs/security-model.md)
- [`docs/security-test-checklist.md`](docs/security-test-checklist.md)
