# 🚀 Guia Prático: Como Montar o Dashboard no Excel

## Passo 1: Preparar os Dados

### Importar dados dos arquivos fornecidos:

1. Abra o primeiro arquivo Excel com os dados brutos
2. Copie todos os dados de subscribers
3. Cole em uma nova planilha chamada **"Dados Brutos"**

### Estrutura esperada de colunas:
```
Subscriber ID | Name | Plan | Start Date | Auto Renewal | Subscription Price | 
Subscription Type | EA Play | EA Play Price | Minecraft Pass | Minecraft Price | 
Coupon Value | Total Value
```

---

## Passo 2: Criar Abas do Dashboard

Crie **5 abas** no seu Excel:

| Aba | Conteúdo |
|-----|----------|
| **Dashboard Principal** | KPIs e gráficos |
| **Dados Brutos** | Todos os registros |
| **Análise por Plano** | Segmentação por plano |
| **Análise por Tipo** | Segmentação por tipo de subscription |
| **Relatório Executivo** | Resumo e insights |

---

## Passo 3: Criar KPIs (Aba: Dashboard Principal)

### Célula B2: Total de Subscribers
```excel
=COUNTA(('Dados Brutos'!A:A))-1
```

### Célula B3: Receita Total
```excel
=SUM('Dados Brutos'!M:M)
```

### Célula B4: Receita Média
```excel
=AVERAGE('Dados Brutos'!M:M)
```

### Célula B5: Taxa de Auto-Renewal
```excel
=COUNTIF('Dados Brutos'!E:E,"Yes")/COUNTA('Dados Brutos'!A:A)-1
```

Formatar B5 como **Porcentagem**.

---

## Passo 4: Criar Tabela de Receita por Plano

Na Aba "Análise por Plano", crie uma Pivot Table:

1. Selecione os dados brutos
2. Inserir → Tabela Dinâmica
3. **Linhas**: Plan
4. **Valores**: 
   - COUNTA de Subscriber ID (como "Qtd")
   - SUM de Total Value (como "Receita")

Exemplo resultado:
```
Plan       | Qtd | Receita
-----------|-----|----------
Core       | 86  | 1200
Standard   | 113 | 3050
Ultimate   | 71  | 4200
TOTAL      | 270 | 8450
```

---

## Passo 5: Criar Gráficos

### Gráfico 1: Pie Chart - Receita por Plano

1. Selecione dados da Pivot Table (Plan + Receita)
2. Inserir → Gráfico → Pizza
3. Título: "Distribuição de Receita por Plano"
4. Cores: Verde (#22C55E) para destaque
5. Adicionar Data Labels com %

### Gráfico 2: Column Chart - Subscribers por Tipo

1. Crie nova Pivot Table com:
   - **Linhas**: Subscription Type
   - **Valores**: COUNTA de Subscriber ID

2. Inserir → Gráfico → Coluna
3. Título: "Subscribers por Tipo de Subscription"
4. Cores: Verde degradado

### Gráfico 3: Line Chart - Receita Mensal

1. Crie tabela com meses e receita:
```
Mês        | Receita
-----------|----------
Janeiro    | 450
Fevereiro  | 650
Março      | 1200
...etc...
```

2. Inserir → Gráfico → Linha
3. Título: "Trend de Receita (2024)"
4. Eixo Y em moeda (R$)

---

## Passo 6: Criar Tabela de Add-ons

Fórmulas para análise:

### Penetração de EA Play
```excel
=COUNTIF('Dados Brutos'!I:I,"Yes")/COUNTA('Dados Brutos'!A:A)-1
```

### Penetração de Minecraft
```excel
=COUNTIF('Dados Brutos'!K:K,"Yes")/COUNTA('Dados Brutos'!A:A)-1
```

### Penetração de Ambos
```excel
=COUNTIFS('Dados Brutos'!I:I,"Yes",'Dados Brutos'!K:K,"Yes")/COUNTA('Dados Brutos'!A:A)-1
```

Formatar como **Porcentagem com 1 casa decimal**.

---

## Passo 7: Formatação Visual

### Headers
- Fundo: Verde escuro (#134252)
- Texto: Branco
- Fonte: Arial, 12pt, Negrito

### KPIs
- Fundo: Verde claro (#2AE6B1)
- Texto: Cinza escuro (#1F2121)
- Fonte: Arial, 16pt, Negrito
- Bordas: Cinza claro

### Gráficos
- Tema: Verde (#22C55E, #9BC848, #2AE6B1)
- Sem linhas de grade desnecessárias
- Legenda posicionada abaixo

---

## Passo 8: Criar Relatório Executivo

Aba "Relatório Executivo" com insights:

```
RELATÓRIO DE VENDAS - Q4 2024

📊 RESUMO EXECUTIVO
- Total de Subscribers: 270
- Receita Total: R$ 8.450,00
- Receita Média: R$ 31,30/subscriber
- Taxa de Renovação: 52%

🎯 TOP INSIGHTS
1. Ultimate é o plano que mais gera receita (50%)
2. Monthly é o tipo mais popular (67% dos subscribers)
3. Minecraft Pass tem melhor adoção (45% vs 35% EA Play)
4. Período de crescimento: Mar-Mai com pico em Maio
5. Desaceleração em Out-Nov indica sazonalidade

💡 RECOMENDAÇÕES
- Focar em conversão para Ultimate
- Aumentar promoção de Minecraft Pass
- Investigar queda em Out-Nov
- Manter foco em Monthly (base da receita)
```

---

## Passo 9: Preparar para GitHub

### Estrutura de Pastas
```
dashboard-vendas-gamepass/
├── README.md (explicação do projeto)
├── GUIA_PRATICO.md (este arquivo)
├── Dashboard_Vendas_GamePass.xlsx
├── dados_brutos_exemplo.csv
└── images/
    └── dashboard_preview.png
```

### Commits Git
```bash
# Iniciar repositório
git init
git add .
git commit -m "Init: Dashboard de Vendas - Game Pass Subscriptions"

# Adicionar arquivo de dados
git add dados_brutos_exemplo.csv
git commit -m "Add: Dados brutos de exemplo"

# Adicionar documentação
git add README.md GUIA_PRATICO.md
git commit -m "Add: Documentação completa do projeto"

# Adicionar dashboard final
git add Dashboard_Vendas_GamePass.xlsx
git commit -m "Add: Dashboard Excel finalizado com análises"

# Enviar para GitHub
git remote add origin https://github.com/seu-usuario/dashboard-vendas-gamepass.git
git branch -M main
git push -u origin main
```

---

## Passo 10: Checklist Final

Antes de fazer o commit final:

- [ ] Todos os KPIs calculando corretamente
- [ ] Gráficos atualizando com dados
- [ ] Formatação visual consistente
- [ ] Headers explicativos em todas as abas
- [ ] Dados brutos sem erros de digitação
- [ ] Fórmulas sem referências quebradas
- [ ] README.md explicando o projeto
- [ ] Arquivo .gitignore criado (se necessário)
- [ ] Repositório no GitHub criado
- [ ] Link do repositório pronto para entrega

---

## 📌 Dicas Extra

### Performance
- Use Pivot Tables em vez de fórmulas complexas
- Minimize cálculos em volumes grandes
- Desative atualização automática se lento

### Manutenção
- Documente fórmulas com comentários
- Mantenha dados brutos intactos
- Crie versões antes de grandes mudanças

### Segurança
- Proteja as abas de dashboard (View Only)
- Use validação de dados para entradas manuais
- Faça backup regular

---

**Pronto! Seu dashboard está completo e pronto para entrega! 🎉**