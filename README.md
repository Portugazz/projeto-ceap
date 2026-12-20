# projeto-ceap

Pipeline de dados da **Cota para o Exercício da Atividade Parlamentar (CEAP)**, a cota parlamentar dos deputados federais, construído com Airflow, DuckDB e dbt.

Projeto de portfólio.

## Objetivo

Coletar os dados públicos de despesas da cota parlamentar disponibilizados pela Câmara dos Deputados, armazená-los e transformá-los em tabelas prontas para análise.

## Stack

| Ferramenta | Papel |
|---|---|
| **Python** (pandas, requests) | Coleta e leitura dos dados |
| **Apache Airflow** | Orquestração do pipeline |
| **DuckDB** | Armazenamento e consultas analíticas |
| **dbt** | Transformação e modelagem dos dados |

## Status

🚧 Em desenvolvimento: ambiente Python configurado; pipeline em construção.

## Como rodar

```bash
git clone https://github.com/Portugazz/projeto-ceap.git
cd projeto-ceap
python -m venv .venv
# Windows: .venv\Scripts\activate | Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python ola.py
```

## Fonte dos dados

[Dados Abertos da Câmara dos Deputados — Cota Parlamentar](https://dadosabertos.camara.leg.br/)

## Licença

[MIT](LICENSE)
