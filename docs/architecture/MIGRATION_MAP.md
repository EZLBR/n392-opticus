# Mapa de migração

## Estado de transição

A estrutura nova foi criada sem alterar os caminhos usados pela aplicação atual. A migração deve ocorrer em etapas pequenas, mantendo build e testes executáveis a cada etapa.

| Origem atual | Destino | Estratégia |
| --- | --- | --- |
| `/src` e `/public` | `/apps/web` | Migrar por feature, começando pelo shell e pelas rotas. |
| `/server` | `/apps/api` | Migrar por módulo, com contratos e testes antes de trocar as rotas. |
| Tipos e schemas duplicados | `/packages/contracts` | Extrair somente depois de identificar consumidores reais. |
| Regras de acesso | `/packages/authorization` | Centralizar políticas, mantendo a decisão final no servidor. |
| Configurações de lint e TS | `/packages/*-config` | Compartilhar após os dois aplicativos estarem configurados. |
| Código legado e backups | arquivo histórico fora do runtime | Remover do produto somente após confirmar que nada é importado. |

## Ordem sugerida

1. Fixar gerenciador de pacotes, versão do Node e comandos do workspace.
2. Criar os shells de `apps/web` e `apps/api` com TypeScript.
3. Definir contratos, autenticação e formato RFC 9457.
4. Migrar uma feature vertical completa, incluindo testes de autorização.
5. Repetir por feature e retirar o código antigo somente ao final.

Nenhuma credencial antiga pode ser reutilizada, mesmo se tiver sido removida do Git.
