# 📊 Dashboard de Vendas - Game Pass Subscriptions

## 📝 Descrição do Projeto

Este projeto apresenta um **Dashboard de Vendas profissional** desenvolvido em Excel, com foco na análise de dados de subscriptions da plataforma Game Pass. O objetivo é transformar dados brutos em **informações visuais claras e úteis**, permitindo uma análise eficaz do desempenho de vendas e tomada de decisões baseadas em dados.

## 🎯 Objetivos

- ✅ Organizar e visualizar dados de subscriptions em um dashboard interativo
- ✅ Apresentar métricas-chave de vendas e receita
- ✅ Facilitar análise de desempenho por plano, tipo de subscription e período
- ✅ Demonstrar competências em análise de dados e visualização de informações

## 📂 Estrutura dos Dados

### Fonte de Dados
Os dados utilizados contêm informações de **~270 subscribers** do serviço Game Pass com:

- **Subscriber ID**: Identificador único
- **Name**: Nome do subscriber
- **Plan**: Tipo de plano (Core, Standard, Ultimate)
- **Start Date**: Data de início da subscription
- **Auto Renewal**: Se possui renovação automática
- **Subscription Price**: Preço da subscription base
- **Subscription Type**: Tipo (Monthly, Quarterly, Annual)
- **Add-ons**: Produtos adicionais (EA Play, Minecraft Pass)
- **Coupon Value**: Desconto aplicado
- **Total Value**: Receita total por subscriber

## 📊 Conteúdo do Dashboard

O arquivo Excel contém as seguintes abas:

### 1. **Dashboard Principal** 
Visualização geral com:
- KPIs principais (Total Subscribers, Receita Total, Receita Média)
- Gráficos de distribuição por plano
- Análise de receita por tipo de subscription
- Trends de crescimento de subscribers

### 2. **Dados Brutos**
Tabela completa com todos os registros de subscribers para análise detalhada

### 3. **Análises Segmentadas**
- Por Plano (Core, Standard, Ultimate)
- Por Tipo de Subscription (Monthly, Quarterly, Annual)
- Por Add-ons (EA Play, Minecraft)
- Taxa de Auto Renewal

### 4. **Métricas de Negócio**
- Receita por Plano
- Receita Média por Tipo
- Ticket Médio
- Taxa de Penetração de Add-ons
- Análise de Coupons

## 🛠️ Ferramentas Utilizadas

- **Microsoft Excel**: Desenvolvimento do dashboard
- **Fórmulas e Funções**: SUMIF, COUNTIF, AVERAGE, PIVOT TABLES
- **Gráficos**: Column Charts, Pie Charts, Line Charts para visualização
- **Formatação Condicional**: Para destacar métricas importantes

## 📈 Instruções para Reprodução

### Pré-requisitos
- Microsoft Excel 2016 ou superior (ou compatível com .xlsx)
- Dados em formato CSV ou Excel com as colunas mencionadas

### Passos

1. **Clonar o repositório**
   ```bash
   git clone https://github.com/seu-usuario/dashboard-vendas-gamepass.git
   cd dashboard-vendas-gamepass
   ```

2. **Abrir o arquivo**
   - Abra `Dashboard_Vendas_GamePass.xlsx` no Excel

3. **Visualizar o Dashboard**
   - Acesse a aba "Dashboard Principal"
   - Todos os gráficos e métricas são atualizados automaticamente

4. **Atualizar com Novos Dados** (opcional)
   - Cole os novos dados na aba "Dados Brutos"
   - O dashboard se atualizará automaticamente

## 📊 Métricas-Chave

| Métrica | Descrição |
|---------|-----------|
| **Total Subscribers** | Quantidade total de clientes ativos |
| **Receita Total** | Somatório de todas as receitas |
| **Receita Média** | Receita média por subscriber |
| **Ticket Médio** | Valor médio de cada transação |
| **Taxa de Renovação** | % de subscribers com auto-renewal ativado |
| **Penetração de Add-ons** | % de clientes com produtos adicionais |

## 💡 Insights Esperados

- Qual plano gera mais receita?
- Qual é o tipo de subscription mais popular?
- Qual é a importância dos add-ons na receita?
- Como está o crescimento ao longo do período?
- Qual é o impacto de descontos (coupons)?

## 🔄 Atualização de Dados

Para manter o dashboard atualizado:

1. Coleta nova planilha de dados
2. Cole na aba "Dados Brutos" (linha após último registro)
3. As fórmulas calculam automaticamente os novos totais
4. Os gráficos se atualizam em tempo real

## 👤 Autor

Desenvolvido como projeto de aprendizado em **Análise de Dados e Visualização de Informações**.

## 📝 Licença

Este projeto é disponibilizado como material de estudo.

---

## 🚀 Como Usar Este Repositório

1. **Visualizar**: Abra o arquivo Excel para ver o dashboard
2. **Estudar**: Analise as fórmulas e técnicas utilizadas
3. **Adaptar**: Use como template para seus próprios dashboards
4. **Compartilhar**: Deixe uma ⭐ se foi útil!

---

**Desenvolvido com ❤️ para análise de dados eficaz**