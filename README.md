# CHECKPOINT_01_1EMA_2SEM

Avaliação Prática — Listas, Tuplas e Dicionários com APIs
Este repositório contém uma avaliação prática desenvolvida em um ambiente Colab, focada na manipulação de estruturas de dados (listas, tuplas e dicionários) e integração com APIs públicas.

Descrição do Projeto
O objetivo é resolver situações-problema utilizando dados de duas APIs:

AwesomeAPI: para cotações de moedas.
OpenWeather: para dados meteorológicos.
O projeto aborda a extração, organização e análise desses dados para simular cenários relacionados a sistemas mecatrônicos, como a estimativa de custos de componentes importados e a decisão operacional para testes de campo baseada em condições climáticas.

Como Executar o Projeto
Clone o Repositório:

git clone <URL_DO_SEU_REPOSITORIO>
cd <NOME_DO_SEU_REPOSITORIO>
Abra no Google Colab: Faça upload do arquivo .ipynb para o Google Colab ou abra-o diretamente no Colab se ele já estiver integrado com seu GitHub.

Configuração da Chave API: Para acessar a API do OpenWeather, você precisará de uma chave de API. Siga os passos:

Obtenha uma chave gratuita no site da OpenWeather.
No Google Colab, clique no ícone "🔑 Segredos" na barra lateral esquerda.
Adicione um novo segredo com o nome OPENWEATHER_API_KEY e cole sua chave API como valor.
Certifique-se de habilitar o acesso a este notebook para o segredo.
Execute as Células: Execute todas as células do notebook em sequência. As primeiras células são responsáveis pela conexão e obtenção dos dados das APIs.

Estrutura do Notebook
O notebook está dividido nas seguintes seções:

Conexão com as APIs: Inicialização das requisições e obtenção de dados de câmbio e clima.
Situação-problema 1 — Componentes para um protótipo mecatrônico:
Questão 1: Tratamento e organização de dados de câmbio em uma lista de tuplas, identificando a maior cotação.
Questão 2: Cálculo do custo total de componentes importados em BRL e identificação do componente de maior custo, utilizando dicionários e a lista de cotações.
Situação-problema 2 — Teste de campo:
Questão 3: Organização de dados meteorológicos brutos em uma lista de dicionários formatada, identificando cidades com menor temperatura e maior velocidade do vento.
Questão 4: Aplicação de critérios operacionais para identificar cidades aprovadas para um teste de campo e geração de um relatório de decisão.
Dependências
O projeto utiliza as seguintes bibliotecas Python, que são parte do ambiente padrão do Google Colab:

requests
google.colab.userdata
