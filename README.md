Desafio Cientista de Dados - Análise de Filmes IMDB
Este projeto foi desenvolvido como parte do Desafio de Ciência de Dados da Indicium, com o objetivo de analisar dados de filmes do IMDB para prever a nota e o faturamento, além de fornecer insights para a tomada de decisão em Hollywood.

Análise e Modelagem
A análise e os modelos foram desenvolvidos em um Jupyter Notebook (Indicium.ipynb), que contém as seguintes etapas:

Análise Exploratória de Dados (EDA): A primeira parte do notebook explora as características das variáveis, a distribuição das notas e do faturamento, e a relação entre elas. Os principais insights incluem a correlação entre a nota do IMDB e a nota da crítica (Meta_score), e a influência do gênero no faturamento médio.

Modelagem de Regressão: Criei dois modelos para prever a nota do IMDB. O Random Forest Regressor foi o modelo escolhido por apresentar as melhores métricas (R² de 0.3492), superando a Regressão Linear.

Modelagem de Classificação: Criei dois modelos para prever se um filme terá faturamento alto ou baixo. O Random Forest Classifier foi selecionado por ter métricas de precisão superiores em comparação com a Regressão Logística.

Instalação e Execução
Para instalar e executar o projeto, siga os passos abaixo:

1. Instalação
Clone este repositório para o seu ambiente local:

git clone [https://github.com/Guswrath/Project-Indicium-Data-Science.git]
cd [LH_CD_GUSTAVO-MARTINS]

Crie um ambiente virtual (recomendado) e instale as dependências:

python -m venv venv
source venv/bin/activate   # No Windows, use: venv\Scripts\activate
pip install -r requirements.txt

2. Execução
Inicie o Jupyter Notebook para visualizar e executar o projeto:

jupyter notebook

Com o Jupyter Notebook em execução, navegue até o arquivo Indicium.ipynb e abra-o. Você pode executar as células sequencialmente para reproduzir toda a análise e os modelos.

