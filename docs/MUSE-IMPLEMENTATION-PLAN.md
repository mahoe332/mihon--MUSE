# MUSE — plano de integração de funcionalidades

Este documento define a ordem e os limites da adaptação de funcionalidades do Komikku ao fork Mihon. A implementação deve preservar a arquitetura, a identidade visual e o comportamento-base do Mihon.

## Regras obrigatórias

- Trabalhar exclusivamente na branch `muse/komikku-features`; não alterar `main`.
- Adaptar componentes e modelos à arquitetura atual do Mihon. Não copiar módulos inteiros do Komikku sem verificar compatibilidade.
- Não adicionar conteúdo adulto, fontes adultas, filtros adultos, etiquetas 18+ ou opções equivalentes.
- Preservar compatibilidade com biblioteca, backups, histórico, downloads, migração e preferências existentes.
- Evitar consultas repetidas ou trabalho pesado na UI; privilegiar SQL/flows e paginação já usados pelo Mihon.

## Serviços de sincronização

Manter apenas os três serviços que o Komikku implementa no seu gestor de sincronização:

1. SyncYomi
2. Google Drive
3. WebDAV

Não adicionar Dropbox, OneDrive ou outros serviços. O Google Drive é a prioridade de utilização, mas os três serviços devem permanecer disponíveis.

A integração deve contemplar preferências, credenciais, autenticação, gestão de conflitos, notificações, migrações de chaves de preferências e inclusão dos dados relevantes nos backups. Antes de portar cada classe, confirmar dependências e diferenças dos modelos de backup do Mihon.

## Funcionalidades e ordem de implementação

### Fase 1 — Atualizações agrupadas
- Agrupar capítulos por obra dentro de cada secção de data.
- Mostrar a capa, o título da obra e o capítulo mais recente no item principal.
- Permitir expandir/recolher os restantes capítulos da obra.
- Manter seleção, marcar como lido, favoritos, apagar, abrir capítulo e download individual.
- Manter o agrupamento eficiente e estável durante atualizações de estado de downloads.

### Fase 2 — Navegar
- Adicionar pesquisa de fontes.
- Preservar os separadores Fontes, Extensões e Migrar.
- Facilitar acesso a fontes recentes e fontes fixadas.
- Mostrar idioma/país/origem quando esses metadados estiverem disponíveis.
- Preservar as ações de abrir, fixar e migrar existentes no Mihon.
- Não adicionar filtros ou resultados relacionados com conteúdo adulto.

### Fase 3 — Estado pessoal “Finalizado”
- Criar um estado pessoal separado do estado editorial da obra (em publicação, concluída, etc.).
- Permitir marcar/desmarcar uma obra como Finalizado.
- Guardar a data em que o utilizador a marcou como Finalizado.
- Disponibilizar filtro e ordenação por data de conclusão, com as mais recentemente finalizadas primeiro.
- Não inferir que uma obra está Finalizada apenas porque a publicação terminou.

### Fase 4 — Retrospectiva de leitura
- Apresentar estatísticas baseadas no histórico local: obras lidas, capítulos lidos, datas do primeiro registo de leitura e evolução temporal quando os dados permitirem.
- Distinguir claramente dados disponíveis de métricas que não podem ser reconstruídas retroativamente.
- Não recolher telemetria adicional para esta funcionalidade.

### Fase 5 — Sincronização
- Integrar SyncYomi, Google Drive e WebDAV, com prioridade de validação no Google Drive.
- Preservar o comportamento de backup/restauro do Mihon e validar sincronização em duas instalações antes de considerar a funcionalidade concluída.
- Garantir que o novo estado pessoal “Finalizado” e a respetiva data são incluídos em backups/sync sem quebrar backups antigos.

## Estado de implementação (30/12/2026)

- [x] Agrupamento inicial de atualizações por obra e data, com expansão dos capítulos anteriores e ações de download por capítulo.
- [x] Pesquisa de fontes por nome e idioma, mantendo os grupos de recentes, fixadas e idioma já existentes no Mihon.
- [ ] Melhorias restantes de Navegar (metadados de país/origem e ajustes de navegação).
- [ ] Estado pessoal Finalizado e data de conclusão.
- [ ] Retrospectiva de leitura.
- [ ] SyncYomi, Google Drive e WebDAV.
- [ ] Build e testes. O clone local não foi possível neste ambiente por indisponibilidade de acesso de rede ao GitHub; a PR foi aberta em draft, mas ainda não recebeu execução/checks do Actions.

## Critérios de aceitação

- Build de debug concluído sem erros.
- Testes existentes relevantes aprovados e testes novos para lógica de agrupamento, estado Finalizado, datas e merge/sync.
- Nenhuma alteração em `main`.
- Nenhum elemento ou funcionalidade +18 introduzido.
- Revisão das diferenças antes de abrir PR.
- Não declarar uma funcionalidade concluída enquanto não estiver implementada e validada.
