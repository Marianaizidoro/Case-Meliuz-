# Análise de Teste A/B — E-mail (Case Técnico)

Análise estatística de um teste A/B realizado em campanha de e-mail, comparando duas linhas de assunto para identificar a versão vencedora com base em evidência de dados.

## Contexto

Base de **50.000 assinantes**, divididos igualmente (50%/50%) entre duas versões de e-mail com conteúdo idêntico, variando apenas a linha de assunto:

- **Versão A:** "🔥 Oferta imperdível! Só hoje: 30% OFF em toda a loja"
- **Versão B:** "😱 Você não vai acreditar nessa promoção!"

## O que o notebook faz

1. Carrega e trata os dados (`data/dados.csv`)
2. Calcula as taxas do funil (abertura → clique → compra) para cada versão
3. Aplica teste estatístico (Z-test de proporções) para validar se as diferenças são significativas
4. Segmenta os resultados por posse de cartão, para checar consistência
5. Verifica o balanceamento da amostra (tempo médio de cadastro)
6. Gera visualizações comparativas
7. Conclui com a recomendação da versão vencedora e a justificativa

## Principal descoberta

A Versão B teve **taxa de abertura maior**, mas a Versão A converteu significativamente mais em todo o restante do funil — **48% mais compras** que a B — mostrando que abertura isolada é uma métrica enganosa quando o objetivo real é conversão em vendas.

## Estrutura do repositório

```
├── Analise_Teste_AB_Email.ipynb   # Notebook principal com toda a análise
├── data/
│   └── dados.csv                  # Base de dados do teste A/B
├── images/                        # Gráficos gerados pela análise
└── requirements.txt                # Dependências Python
```

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook Analise_Teste_AB_Email.ipynb
```

## Tecnologias utilizadas

- Python 3
- pandas — manipulação de dados
- numpy / scipy — cálculos estatísticos (teste Z de proporções)
- matplotlib — visualizações
