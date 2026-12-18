# AutoPeças Hub

Repositório: `autopecas-hub`.

Hub de projetos digitais para o segmento de autopeças.

Este repositório organiza, em um só lugar, projetos de catálogo, carteira de clientes, vendas, relacionamento e automações para lojas de autopeças. Cada loja ou iniciativa ganha um diretório próprio em `projects/`, enquanto componentes, modelos e aprendizados reutilizáveis ficam em `shared/` e `templates/`.

## Projetos

| Projeto | Diretório | Objetivo |
| --- | --- | --- |
| Disppar Autopeças | [`projects/disppar`](projects/disppar) | Catálogo de produtos, carteira de clientes do balcão e das ligações, histórico de compras e mensagens de relacionamento. |

## Estrutura

```text
autopecas-hub/
├── projects/   # um diretório por loja/projeto do segmento
│   └── disppar/
├── shared/     # componentes e utilidades reutilizáveis entre projetos
├── templates/  # modelos para iniciar novos projetos de autopeças
└── docs/       # decisões, arquitetura e convenções do hub
```

## Convenções

- Novos projetos entram em `projects/<nome-do-projeto>/`, com README próprio.
- Dados sensíveis de clientes, senhas, tokens e tabelas internas não são versionados.
- Arquivos grandes de catálogo ficam fora do Git; o repositório guarda código, documentação e modelos de importação.
- O que for reutilizável por outras lojas deve nascer em `shared/`, não preso a um projeto específico.
