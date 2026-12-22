<div align="center">

<img src="https://avatars.githubusercontent.com/u/128098152?v=4&s=208" alt="Big Data Estácio" width="104" />

# Big Data Estácio

**Ciência de dados, Big Data e BI aplicados a um negócio de verdade.** Projetos do curso de Sistemas de Informação da Estácio Florianópolis que pegam as vendas de um bar e restaurante no sul da Ilha, limpam, analisam e devolvem painéis que a gestão usa para tomar decisões.

[![Estácio](https://img.shields.io/badge/Est%C3%A1cio-Sistemas_de_Informa%C3%A7%C3%A3o-0B3D91?style=for-the-badge)](https://github.com/Sistemas-de-Informacao-Estacio)
[![Painel](https://img.shields.io/badge/Painel-Streamlit_ao_vivo-FF4B4B?style=for-the-badge)](https://bigdataestacio.streamlit.app)
[![Stack](https://img.shields.io/badge/Stack-Python_%C2%B7_Pandas_%C2%B7_Spark-3776AB?style=for-the-badge)](#stack)
[![Restaurante](https://img.shields.io/badge/Restaurante-Pedacinho_do_C%C3%A9u-142220?style=for-the-badge)](https://github.com/sistemas-saas-restaurante)

[O que fazemos](#o-que-fazemos) · [Em números](#em-números) · [Pipeline](#pipeline-de-dados) · [Stack](#stack) · [Repositórios](#repositórios) · [Como trabalhamos](#como-trabalhamos)

</div>

---

### O que fazemos

O ponto de partida é sempre um dado real: relatórios de vendas do PDV, planilhas de consumo e o cardápio do
restaurante. A organização reúne o caminho inteiro, da coleta ao painel, e os ambientes usados para estudar cada etapa.

| Coleta e limpeza | Análise | Entrega |
|---|---|---|
| Leitura das vendas exportadas do PDV (CSV e planilhas), padronização de datas, categorias e valores | Vendas por período, categoria e item, com relatórios por categoria em Plotly | Painéis em Streamlit com gráficos em Plotly, filtros por período e exportação |
| Tratamento de itens duplicados, cancelamentos e cortesias antes de qualquer conta | Exploração em notebooks Jupyter antes de virar painel | Sistema de gestão do cardápio com cadastro, edição e relatórios por categoria |
| Ambiente reproduzível em Docker e devcontainer para todo aluno rodar igual | Volumes maiores em PySpark, num cluster local montado por docker-compose | API REST e deploy em Heroku e Render para quem consome os dados fora do painel |

### Em números

| | |
|---|---|
| **7** repositórios, **5** de código próprio | **1** painel público no Streamlit Cloud |
| **Python** em todo o pipeline: Pandas, Plotly, PySpark e Jupyter | **2** forks de referência da comunidade Streamlit |
| Cluster **Apache Spark** de nó único ou com vários workers | Ambiente pronto no **GitHub Codespaces** com devcontainer |

### Pipeline de dados

```mermaid
flowchart LR
  A["PDV do restaurante<br/>vendas em CSV e planilhas"] --> B["Pandas<br/>limpeza e padronização"]
  B --> C[("Base consolidada<br/>MySQL / arquivos")]
  C --> D["Análise exploratória<br/>Jupyter"]
  C --> E["PySpark<br/>volumes maiores"]
  D --> F["Streamlit + Plotly<br/>painéis da gestão"]
  E --> F
  C --> G["API REST<br/>Heroku e Render"]
  F --> H(("Decisão da gestão"))
```

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Codespaces](https://img.shields.io/badge/GitHub_Codespaces-181717?style=flat-square&logo=github&logoColor=white)
![Heroku](https://img.shields.io/badge/Heroku-430098?style=flat-square&logo=heroku&logoColor=white)

### Repositórios

#### Análise e BI do restaurante

| Repositório | O que tem | Acesso |
|---|---|---|
| [data-analytics](https://github.com/big-data-estacio/data-analytics) | Análise de dados de um bar e restaurante no sul da Ilha de Florianópolis: coleta, limpeza e exploração das vendas em Python e Jupyter, com dashboards em Streamlit para apoiar decisões estratégicas da gestão. | público |
| [big-data](https://github.com/big-data-estacio/big-data) | Aplicação de Big Data e análise de dados em Python com Streamlit para o restaurante Marmitex: dashboards, relatórios, API, ambiente Docker e devcontainer, pre-commit, Husky e deploy por Procfile. | público |
| [data](https://github.com/big-data-estacio/data) | Sistema de gestão de restaurante em Python, Streamlit e Pandas: cadastro, atualização, visualização e exclusão de itens do cardápio, relatórios de vendas por categoria com Plotly, banco MySQL, API REST, Docker e deploy no Heroku e Render. | público |

#### Ambientes de estudo e engenharia de dados

| Repositório | O que tem | Acesso |
|---|---|---|
| [apache-spark](https://github.com/big-data-estacio/apache-spark) | Ambiente de PySpark com Docker: cluster Apache Spark de nó único ou com vários workers via docker-compose, montando pastas de dados e código, com scripts PySpark e notebooks Jupyter para estudos de Big Data. | privado |
| [jupyter-data](https://github.com/big-data-estacio/jupyter-data) | Ambiente de estudos de ciência de dados com Jupyter Notebooks no GitHub Codespaces: notebooks prontos em Python para explorar, limpar e visualizar dados, com devcontainer e dependências configuradas. | público |

#### Referências da comunidade

Forks mantidos como referência de estudo, com o crédito ao projeto original.

| Repositório | O que tem | Acesso |
|---|---|---|
| [Streamlit-Authenticator](https://github.com/big-data-estacio/Streamlit-Authenticator) | Fork do Streamlit-Authenticator: módulo seguro de autenticação para validar credenciais de usuários em aplicações Streamlit, com login, logout, cadastro, recuperação de senha e cookies de sessão. Distribuído pelo PyPI. | público · fork de [mkhorasani/Streamlit-Authenticator](https://github.com/mkhorasani/Streamlit-Authenticator) |
| [best-of-streamlit](https://github.com/big-data-estacio/best-of-streamlit) | Fork do best-of-streamlit: galeria ranqueada com os melhores apps Streamlit da comunidade, organizados em categorias e atualizados automaticamente com métricas do GitHub. | público · fork de [jrieke/best-of-streamlit](https://github.com/jrieke/best-of-streamlit) |

O painel publicado no Streamlit Cloud e os sistemas que vieram depois (BI, apps e o PDV) ficam na organização
[sistemas-saas-restaurante](https://github.com/sistemas-saas-restaurante).

### Como trabalhamos

- **Dado real, sem dado inventado.** Toda análise parte de um relatório exportado do restaurante; quando um número não
  existe, o painel mostra que falta, não estima.
- **Limpeza antes da conta.** Cancelamentos, cortesias e itens duplicados saem antes de qualquer média ou soma.
- **Ambiente reproduzível.** Docker, devcontainer e Codespaces: o notebook que roda numa máquina roda em todas.
- **Notebook explora, aplicação entrega.** A análise nasce no Jupyter e só vai para o Streamlit quando a pergunta da
  gestão está clara.
- **pt-BR em tudo**: código comentado, nomes de colunas e painéis em português, valores em reais.

### Contato

[Sistemas de Informação Estácio](https://github.com/Sistemas-de-Informacao-Estacio) · [estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · Big Data Estácio</sub>
