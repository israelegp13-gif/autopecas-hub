# Disppar Autopeças

Projeto inicial do AutoPeças Hub, criado para a Disppar Autopeças (Paranoá).

## Objetivo

Ajudar no atendimento de balcão e por ligação, enriquecer a carteira de clientes e oferecer peças com agilidade, usando catálogo, histórico de compras e mensagens preparadas de relacionamento.

## Escopo

- Catálogo de produtos com código, nº de fábrica, descrição, marca, aplicação, preço e estoque das lojas DPR e DSS.
- Carteira de clientes/leads com origem do atendimento (balcão ou ligação), veículo e peça de interesse.
- Histórico de compras por cliente (carro, peça, data, quantidade e valor).
- Mensagens preparadas de pós-compra, orçamento, oferta e reativação para WhatsApp.
- Importação e atualização da tabela de produtos sem duplicar registros.

## Estrutura sugerida

```text
disppar/
├── docs/   # regras de negócio, fluxos de atendimento e decisões
└── data/   # apenas modelos/exemplos; dados reais não são versionados
```

## Observações

- Preços e estoques importados devem sempre exibir a data da tabela de origem.
- Nenhum dado pessoal de cliente, senha ou token deve ser commitado neste repositório.
