# Opticus API

Destino da API da nova arquitetura.

- `src/config`: configuração validada e carregamento do ambiente.
- `src/errors`: modelo RFC 9457 e catálogo de problemas.
- `src/infrastructure`: banco, observabilidade e integrações externas.
- `src/middleware`: autenticação, autorização, validação e tratamento de erros.
- `src/modules`: casos de uso organizados por domínio.
- `src/shared`: utilitários sem dependência de domínio.
- `tests`: testes unitários, integração e segurança.

O backend atual continua em `/server` durante a migração incremental.
