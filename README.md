### 1. Entidades de Domínio

As entidades representam os conceitos centrais do negócio que possuem identidade única e ciclo de vida:

* **Produto (Product):** Representa o item rastreado no estoque. Possui identificador único (ID/código de rastreio), atributos descritivos (como cor, tamanho) e regras de estoque (quantidade mínima/limite de segurança e saldo atual).
* **Movimentação de Estoque / Histórico de Estoque (StockMovement):** Registra cada entrada, saída ou ajuste de itens para rastrear a trajetória e tendências ao longo do tempo.
* **Venda (Sale / Order):** Registra as transações comerciais (produtos vendidos, quantidades, datas, valores e cálculo de lucro) para alimentar os relatórios históricos.
* **Ordem de Compra (PurchaseOrder):** Documento/registro criado para reposição de estoque com base no atingimento de limites mínimos e previsões de demanda.
* **Fornecedor (Supplier):** Entidade externa ou interna que fornece os produtos e fornece informações sobre prazos de entrega e remessas.
* **Alerta / Notificação (Alert / Notification):** Registro dos avisos gerados quando itens atingem níveis críticos de estoque.

*(Obs: Detalhes como "Tamanho", "Cor" e "Período de Venda" podem ser modelados como **Value Objects** associados a essas entidades).*

### 2. Ações (Casos de Uso da Aplicação)

Os casos de uso representam as operações e fluxos de negócio executados pelos atores ou por processos automáticos do sistema:

* **Cadastrar / Rastrear Produto:** Permitir o cadastro de novos produtos com identificação única e atributos (cor, tamanho), além de acompanhar seu histórico de movimentação.
* **Configurar Limite Mínimo de Estoque:** Definir e atualizar a quantidade mínima de segurança para cada produto.
* **Emitir Alertas de Estoque Baixo:** Detectar quando um produto atinge ou fica abaixo da quantidade mínima e disparar notificações (via painel do sistema e envio de e-mail).
* **Consultar Histórico de Vendas e Desempenho:** Visualizar métricas consolidadas por período (quantidade vendida, lucro por produto, itens mais vendidos).
* **Analisar Tendências de Estoque:** Visualizar a evolução e histórico dos níveis de estoque ao longo do tempo para apoiar o planejamento.
* **Gerar Ordens de Compra Automaticamente:** Criar e gerenciar pedidos de compra sugeridos com base nos limites mínimos e tendências de vendas.
* **Integrar e Atualizar Status com Fornecedores:** Receber e sincronizar previsões e prazos de entrega de novas remessas diretamente dos fornecedores.