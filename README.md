# Gerenciamento de Estoque

## Entities
- Produto
- Estoque
- Vendas
- ondem de compra
- fornecedor
- Alerta (Notificação)

## UseCases
### Gerenciar Produto
  - Cadastrar produto
  - Atualizar informações (cor, tamanho, descrição, etc.)
  - Consultar detalhes do produto
  - Excluir produto

### Gerenciar Estoque
  - Registrar entrada de produtos
  - Registrar saída de produtos
  - Definir e atualizar quantidade mínima por produto
  - Rastrear movimentações de produtos

### Monitorar Estoque
  - Verificar se estoque está abaixo do mínimo
  - Gerar alertas automáticos (e-mail + notificação no sistema)
  - Visualizar tendências de estoque ao longo do tempo

### Gerenciar Vendas
  - Registrar venda (produto, quantidade, valor)
  - Consultar histórico de vendas
  - Gerar relatórios (quantidade vendida, lucro por produto, produtos mais vendidos, etc.)

### Gerenciar Ordens de Compra
  - Criar ordem de compra manualmente
  - Criar ordem de compra automática (baseada em estoque mínimo e tendências de venda)
  - Consultar status da ordem de compra
  - Atualizar status (ex.: recebido)

### Gerenciar Fornecedores
  - Cadastrar fornecedor
  - Atualizar informações de fornecedor
  - Consultar fornecedores
  - Receber atualizações sobre prazos de entrega

### Relatórios e Análises
  - Relatório de vendas por período
  - Relatório de lucro por produto
  - Produtos mais vendidos
  - Tendências de estoque