# ADR-0001: Fundação do monorepo

- Status: proposto
- Data: 2026-08-17

## Contexto

O projeto possui frontend React e backend Node em estruturas independentes, além de código legado e backups misturados ao runtime. A equipe pretende reformular o produto sem interromper o estado atual.

## Decisão

Preparar um monorepo com aplicativos em `apps/`, pacotes compartilhados em `packages/` e decisões/documentação em `docs/`. O código existente permanece onde está até que cada parte tenha um destino funcional e testado.

## Consequências

- a migração pode ser incremental e reversível;
- contratos e políticas de autorização ganham responsáveis claros;
- haverá duplicação temporária durante a transição;
- a escolha final de gerenciador, framework da API e banco deve ser registrada em ADRs próprios.
