# Loja Online – Priorização de Hipóteses e Análise de Teste A/B

Este projeto tem dois objetivos estratégicos:

1. Priorizar hipóteses de crescimento usando frameworks quantitativos.
2. Avaliar um teste A/B para decidir, com base estatística, qual versão gera mais receita.

O foco não é apenas gerar métricas, mas sustentar uma decisão de negócio clara: **escalar, descartar ou continuar testando**.

---

# 🎯 Objetivo

- Identificar quais hipóteses têm maior potencial de retorno.
- Avaliar impacto real de uma mudança no produto via teste A/B.
- Tomar decisão baseada em dados, não em intuição.

---

# 📂 Conjuntos de Dados

### Parte 1 – Hipóteses
`/datasets/hypotheses_us.csv`

- Hypotheses  
- Reach  
- Impact  
- Confidence  
- Effort  

---

### Parte 2 – Teste A/B

`/datasets/orders_us.csv`
- transactionId
- visitorId
- date
- revenue
- group

`/datasets/visits_us.csv`
- date
- group
- visits

---

# 1️⃣ Preparação dos Dados

### Etapas de pré-processamento:

- Conversão de datas para datetime
- Verificação de duplicatas
- Remoção de visitantes presentes nos dois grupos (A e B)
- Validação de consistência entre pedidos e visitas
- Conversão de tipos numéricos

---

# PARTE 1 – Priorização de Hipóteses

## 📌 Framework ICE

Fórmula:

ICE = (Impact × Confidence) / Effort

Procedimento:

- Calcular score ICE
- Ordenar hipóteses em ordem decrescente
- Identificar Top 3 prioridades

### Interpretação:
ICE ignora alcance. Pode supervalorizar hipóteses de impacto alto, mas pouco escaláveis.

---

## 📌 Framework RICE

Fórmula:

RICE = (Reach × Impact × Confidence) / Effort

Procedimento:

- Calcular score RICE
- Ordenar hipóteses
- Comparar com ranking ICE

---

## 📊 Comparação ICE vs RICE

Análise:

- Hipóteses com alto impacto, mas baixo alcance, caem no ranking.
- Hipóteses com grande alcance sobem significativamente.
- RICE tende a ser mais orientado a crescimento.

Conclusão estratégica:

Se o objetivo é receita total, RICE é mais adequado.
Se o objetivo é validar impacto qualitativo, ICE pode ser suficiente.

---

# PARTE 2 – Análise do Teste A/B

---

## 1️⃣ Receita acumulada por grupo

- Cálculo da receita cumulativa diária.
- Gráfico comparando grupo A vs grupo B.

Objetivo:
Identificar tendência de liderança e estabilidade.

---

## 2️⃣ Ticket médio acumulado

- Receita acumulada / número acumulado de pedidos.

Objetivo:
Verificar se crescimento vem de:
- Mais pedidos
- Pedidos maiores

---

## 3️⃣ Diferença relativa no ticket médio (B vs A)

Fórmula:

(B - A) / A

Interpretação:
Se estabiliza acima de 0 → B superior.
Se oscila → possível influência de outliers.

---

## 4️⃣ Taxa de conversão diária

Conversão = pedidos / visitas

Gráfico diário para A e B.

Objetivo:
Identificar consistência ou volatilidade.

---

## 5️⃣ Diferença relativa na conversão cumulativa

Mostra se grupo B mantém vantagem estrutural.

---

# Tratamento de Anomalias

---

## 6️⃣ Percentis 95 e 99 – pedidos por usuário

Define limite superior aceitável.
Usuários acima do percentil 99 são considerados anômalos.

---

## 7️⃣ Dispersão dos preços dos pedidos

Scatter plot para identificar:
- Pedidos extremamente altos
- Distribuição assimétrica

---

## 8️⃣ Percentis 95 e 99 – valor do pedido

Define limite para remoção de outliers de receita.

---

# Testes Estatísticos

Teste não paramétrico recomendado:
Mann-Whitney U (distribuições assimétricas).

Nível de significância:
α = 0.05

---

## 9️⃣ Diferença na conversão (dados brutos)

- H0: Conversões iguais
- H1: Conversões diferentes

---

## 🔟 Diferença no ticket médio (dados brutos)

Mesmo procedimento.

---

## 1️⃣1️⃣ Diferença na conversão (dados filtrados)

Após remoção de outliers.

Objetivo:
Verificar se significância persiste.

---

## 1️⃣2️⃣ Diferença no ticket médio (dados filtrados)

Confirma se resultado não depende de poucos valores extremos.

---

# 1️⃣3️⃣ Decisão Final

Com base em:

- Tendência da receita acumulada
- Conversão cumulativa
- Estabilidade após remoção de anomalias
- Significância estatística

Possíveis decisões:

1. Parar o teste e declarar vencedor.
2. Parar o teste e concluir que não há diferença.
3. Continuar o teste.

A decisão deve considerar:

- Significância estatística
- Tamanho do efeito
- Consistência temporal
- Impacto financeiro real

---

# 📊 Métricas-Chave Utilizadas

- ICE
- RICE
- Receita acumulada
- Ticket médio
- Taxa de conversão
- Diferença relativa
- Percentis 95/99
- Mann-Whitney U
- p-value

---

# 📌 Resultado Final

Notebook estruturado com:

- Priorização estratégica de hipóteses
- Análise completa de teste A/B
- Tratamento de anomalias
- Testes estatísticos robustos
- Decisão final fundamentada em dados

---

## 📦 Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/rodriguesbrian/tt9_online_store_project
cd tt9_online_store_project