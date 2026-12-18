# Arquitetura do AutoPeças Hub

## Princípios

- Um repositório, vários projetos do mesmo segmento.
- Cada projeto é independente em `projects/`, mas compartilha padrões em `shared/`.
- Catálogos grandes são importados por código do produto, de forma idempotente, sem duplicar registros.
- Busca de produtos deve ser paginada e filtrável por código, marca, aplicação e estoque.
- Toda informação de preço/estoque exibida deve indicar a data da tabela de origem.
