# MVP – Análise Exploratória e Pré-Processamento: Advisories ICS da CISA (2010–2026)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gusb1904/MVP-EDA-ICS-Advisories/blob/main/MVP_EDA_ICS_Advisories.ipynb)

**Autor:** Gustavo Barbosa · Pós-graduação em Data Science & Analytics – PUC-Rio  
**Entrega:** MVP de Análise Exploratória e Pré-Processamento de Dados

## Problema
Times de segurança OT usam os *advisories* ICS publicados pela CISA para decidir o que corrigir primeiro em plantas industriais, subestações e hospitais. Este trabalho caracteriza a base consolidada desses avisos (4.123 registros, 2010–2026), diagnostica a qualidade dos dados e investiga três perguntas:

| | Pergunta | Resultado |
|---|---|---|
| **H1** | A proporção de advisories críticos (CVSS ≥ 9,0) aumentou de 2016–2020 para 2021–2026? | **Não sustentada.** 26,0% → 28,4%, com ICs sobrepostos. O volume mais que triplicou e o score mediano subiu de 7,6 para 8,0. |
| **H2** | Os fabricantes com mais avisos são os mais severos? | **Não.** A Siemens tem 1.072 avisos e mediana igual à geral (7,8). Spearman volume × mediana ρ = 0,07. |
| **H3** | Avisos com mais CVEs têm score mais alto? | **Sim.** Mediana de 7,5 (1 CVE) a 9,3 (10+), provavelmente por efeito do score cumulativo (máximo). |

## Dados
- **Fonte:** [ICS Advisory Project](https://github.com/icsadvprj/ICS-Advisory-Project/tree/main/ICS-CERT_ADV), arquivo `CISA_ICS_ADV_Master.csv`, commit `de703b1` (19/11/2026), obtido em 21/11/2026.
- **Cópia neste repositório:** `data/CISA_ICS_ADV_Master_20261119.csv`. O notebook a carrega por URL pública e, se ela falhar, usa o commit fixado no repositório original. Não é necessária conta nem credencial.
- **Licença:** Open Database License (ODbL) v1.0 – © ICS Advisory Project. A cópia é redistribuída sob a mesma licença, com atribuição. Os dados são públicos e não contêm informações pessoais.

## Como executar
1. Clique no botão **Abrir no Colab** acima.
2. Use *Ambiente de execução → Executar tudo*. A execução completa leva menos de 1 minuto.

Para executar localmente: `pip install -r requirements.txt` e depois rode o notebook a partir da raiz do repositório (o arquivo em `data/` é lido diretamente).

## Estrutura do notebook
1. Definição do problema (unidade de observação, H1–H3, objetivo analítico)
2. Fonte, condições de uso e dicionário de variáveis
3. Ambiente e carga
4. Análise exploratória: ausências, duplicidades, inconsistências, extremos, distribuições
5. Pré-processamento e decisões **D1–D4** (deduplicação, severidade CVSS v2→v3, score ausente, setores multivalorados), cada uma com comparação de alternativas
6. Relações e respostas às perguntas (**D5**, recorte temporal)
7. Preparação para uso preditivo futuro (**D6**, divisão temporal e transformações ajustadas só no treino)
8. Conclusões · 9. Referências · 10. Declaração de uso de IA · 11. Checklist

## Estrutura do repositório
```
├── MVP_EDA_ICS_Advisories.ipynb   # notebook-relatório (executado, com saídas)
├── data/
│   └── CISA_ICS_ADV_Master_20261119.csv
├── requirements.txt
├── LICENSE-DATA.md                # termos da ODbL para os dados
└── README.md
```

## Dependências
Python 3.10+, numpy, pandas, matplotlib, seaborn, scipy e scikit-learn (versões em `requirements.txt`). Testado com pandas 3.0.5 / scikit-learn 1.9.1 e com o conjunto padrão do Colab (pandas 2.2.2 / scikit-learn 1.6.1).

## Uso de IA
Desenvolvido com apoio do Claude (Anthropic). Os detalhes estão na seção 10 do notebook.
