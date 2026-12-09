# Telecom X: análise exploratória da evasão de clientes (churn)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Almeidadp/challenge-TelecomX-Alura/blob/main/TelecomX_BR.ipynb)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-ETL%20e%20EDA-150458?logo=pandas&logoColor=white)
![Licença](https://img.shields.io/badge/licença-MIT-lightgrey)

Processo de ETL e análise exploratória para entender por que os clientes da Telecom X, operadora fictícia do
desafio Alura ONE (Oracle Next Education), cancelam o serviço. Esta é a **etapa 1** do desafio; a base tratada
aqui alimenta os modelos preditivos da [etapa 2](https://github.com/Almeidadp/Challenge_TelecomX_2).

---

## Resumo dos resultados

| Indicador | Valor |
|---|---|
| Registros recebidos da API | 7.256 |
| Clientes com status de evasão informado | **7.032** |
| Taxa de evasão | **26,6%** |
| Evasão no 1º ano de contrato | **47,7%** |
| Evasão em contratos mensais | **42,7%** (contra 2,8% nos de dois anos) |

### Taxa de evasão por perfil

| Variável | Grupo de maior evasão | Grupo de menor evasão |
|---|---|---|
| Tempo de contrato | 0–12 meses: 47,7% | mais de 60 meses: 6,6% |
| Tipo de contrato | mensal: 42,7% | dois anos: 2,8% |
| Forma de pagamento | boleto eletrônico (*electronic check*): 45,3% | cartão de crédito automático: 15,3% |
| Internet | fibra óptica: 41,9% | sem internet: 7,4% |
| Idade | idosos: 41,7% | não idosos: 23,7% |

## Principais achados

- **O risco se concentra no início do contrato**: quase metade dos clientes com até 12 meses cancela, e a evasão
  cai de forma contínua com o tempo de casa.
- **Contratos longos protegem**: no contrato mensal a evasão é 15 vezes maior do que no contrato de dois anos.
- **Valor mensal pesa**: a mediana da cobrança mensal de quem cancelou foi de US$ 79,65, contra US$ 64,45 de quem
  permaneceu.
- **Idosos** e clientes de **fibra óptica** também cancelam mais que a média.

## Recomendações ao negócio

- Programa de acompanhamento nos primeiros meses de contrato.
- Incentivo à migração do plano mensal para contratos anuais (descontos progressivos).
- Revisão de preço ou de pacote para clientes de cobrança mensal alta e de fibra óptica.
- Atendimento dedicado a clientes idosos.

## Metodologia

1. **Extração**: leitura dos dados em JSON hospedados no GitHub e conversão para DataFrame.
2. **Transformação**: expansão das colunas aninhadas (dicionários), correção de tipos, tratamento de valores
   vazios e duplicados, padronização de categorias.
3. **Novas variáveis**: `GrupoTenure` (faixas de tempo de contrato), `CobrancaDiaria`, `Idoso` e `NovoCliente`.
4. **Carga**: exportação da base tratada em CSV.
5. **Análise exploratória**: distribuição do churn, comparação de variáveis numéricas e categóricas entre quem
   cancelou e quem ficou, e matriz de correlação.

## Tecnologias

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter

## Estrutura do repositório

    challenge-TelecomX-Alura/
    ├── TelecomX_BR.ipynb             notebook com ETL e análise exploratória
    ├── dados_tratados_telecomX.csv   base tratada (saída do ETL)
    ├── df.csv                        base intermediária
    ├── LICENSE
    └── README.md

## Como reproduzir

1. Abra o notebook no Colab pelo botão no topo desta página.
2. Execute as células em ordem. Os dados de entrada são lidos direto do GitHub.

## Autor

**Danilo Pelaes de Almeida**<br>
Biólogo (CRBio-02) · Mestre em Ciências Ambientais · Doutorando em Biodiversidade Tropical (UNIFAP)

[LinkedIn](https://www.linkedin.com/in/danilo-almeida-00107b64) · [Currículo Lattes](https://busca-cv-lattes.cnpq.br/curriculo/6018543704629753) · danilopelaes@gmail.com
