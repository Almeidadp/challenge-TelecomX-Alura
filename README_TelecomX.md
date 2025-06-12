# 📊 Projeto Telecom X – Análise de Churn de Clientes

Este projeto foi desenvolvido como parte de um desafio de análise de dados para a empresa fictícia **Telecom X**, que busca entender os principais fatores que levam à **evasão de clientes (churn)**. A análise foi feita utilizando Python e bibliotecas como Pandas, Seaborn e Matplotlib.

---

## 🛠️ Etapas Realizadas

1. **Extração dos Dados**
   - Coleta dos dados via API (JSON hospedado no GitHub).
   - Conversão e normalização em DataFrame com Pandas.

2. **Transformação**
   - Expansão de colunas compostas (dicionários).
   - Conversão de tipos e tratamento de valores ausentes.
   - Criação de novas features:
     - `GrupoTenure` – agrupamento por tempo de contrato.
     - `CobrancaDiaria` – valor mensal convertido para diário.
     - `Idoso` e `NovoCliente` – perfis de risco.

3. **Carga**
   - Salvamento dos dados tratados em CSV.

4. **Análise Exploratória**
   - Visualização da distribuição de churn.
   - Identificação de padrões por tempo de contrato, idade e cobrança mensal.

---

## 🔍 Principais Descobertas

- **Clientes com menos de 12 meses** são os que mais cancelam.
- **Idosos** e **clientes novos** têm maior propensão ao churn.
- **Cobranças mensais mais altas** estão associadas a maior evasão.

---

## ✅ Estratégias Recomendadas

- Criar **programas de retenção nos primeiros 6 meses**.
- Estimular contratos mais longos com **descontos progressivos**.
- Oferecer **planos escalonáveis** para quem paga mais.
- Criar suporte dedicado para **clientes idosos**.

---

## 🔮 Próximos Passos

- Desenvolver **modelos preditivos** com Machine Learning.
- Calcular e analisar o **Lifetime Value** por perfil.
- Aplicar **clusterização** para segmentação inteligente.
- Construir **dashboards interativos** para monitoramento contínuo.

---

Projeto desenvolvido com foco em transformar dados brutos em decisões estratégicas e ações de negócio para redução de churn na Telecom X.
