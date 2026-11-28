# Napp’s Pizza — Controle de Estoque e Compras

O **Napp’s Pizza — Estoque e Compras** é uma aplicação web leve, moderna e responsiva desenvolvida para otimizar a gestão de estoque, controle de compras e acompanhamento financeiro de insumos em pizzarias e estabelecimentos gastronômicos.

Desenvolvida como uma **Single Page Application (SPA)** em um único arquivo HTML, a aplicação roda diretamente no navegador, sem necessidade de instalação de dependências ou servidores backend, oferecendo alta performance, suporte a armazenamento local e sincronização.

---

## Funcionalidades

### Dashboard e Controle Financeiro
* **Indicadores em Tempo Real:** Visualização rápida de itens com estoque crítico (zerado) ou em alerta (abaixo do mínimo).
* **Previsão de Gastos:** Cálculo automático do valor orçado para a próxima compra.
* **Análise de Variação:** Comparativo entre o custo **previsto vs. gasto real**, destacando economias ou desvios em percentual e valor (R$).
* **Histórico Financeiro:** Acumulado de compras realizadas com balanço geral.

### Gestão de Estoque
* **Cadastro Completo:** Controle por nome, categoria (insumo, bebida, embalagem, descartável), fornecedor, unidade de medida, estoque atual, mínimo e valores unitários.
* **Ajuste Rápido:** Incremento ou decremento direto na tabela (`+` / `-`).
* **Status Visual Dinâmico:** Badges automáticas com cores para status **Crítico**, **Alerta** e **Ok**.
* **Filtros e Visualização:** Filtragem por fornecedor específico e opção de exibir apenas itens que precisam de compra.

### Registro e Histórico de Compras
* **Entrada de Mercadoria:** Fluxo simplificado para registrar a chegada de produtos e atualizar automaticamente o estoque.
* **Auditoria por Compra:** Histórico detalhado por data e local de compra, permitindo conferir itens recebidos e desvios de orçamento.

### Relatórios e Exportação
* **Copiar para WhatsApp:** Gera uma lista de compras formatada para ser enviada diretamente a fornecedores via mensagem.
* **Relatório em Excel (.xlsx):** Exportação completa contendo três abas (*Resumo Executivo*, *Posição do Estoque* e *Histórico de Compras/Desvios*) formatadas via biblioteca `ExcelJS`.
* **Relatório em Texto (.txt):** Geração de arquivo de texto detalhado com balanço geral do estoque.

---

## Tecnologias Utilizadas

* **HTML5 & CSS3 Nativo:** Interface moderna com suporte a *Dark Mode*, variáveis CSS e tipografia *Plus Jakarta Sans*.
* **JavaScript (Vanilla ES6+):** Lógica da aplicação limpa, sem a necessidade de frameworks externos.
* **[ExcelJS](https://github.com/exceljs/exceljs):** Manipulação e exportação de planilhas Excel avançadas diretamente no client-side.

---

## Como Executar o Projeto

1. **Uso Local:**
   * Baixe o arquivo `napps-pizza-estoque.html`.
   * Abra-o em qualquer navegador web moderno (Google Chrome, Firefox, Edge, Safari).

2. **Hospedagem no GitHub Pages:**
   * Renomeie o arquivo `napps-pizza-estoque.html` para `index.html` no repositório.
   * Acesse **Settings** > **Pages** no GitHub e escolha a branch principal (`main` ou `master`).
   * A aplicação estará pronta para acesso direto pelo celular ou desktop.

---

## Licença

Este projeto é livre para uso, modificação e distribuição para fins pessoais ou comerciais.
