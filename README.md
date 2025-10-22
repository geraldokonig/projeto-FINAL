FungoEye: Sistema de Análise Remota de Fungos

O FungoEye é uma aplicação de desktop desenvolvida em Python (usando Tkinter) para simular e gerenciar a análise de imagens capturadas de um ambiente de cultivo. Ele simula a classificação de contaminação por fungos e permite ao usuário revisar o lote de imagens, salvar relatórios e mover os arquivos processados para o histórico.

A arquitetura utiliza múltiplas telas (Menu Principal e Tela de Análise) para garantir uma navegação fluida e profissional.

Pré-requisitos e Instalação

Para executar o FungoEye, você precisa ter o Python instalado (versão 3.6 ou superior) e as seguintes bibliotecas:

Instalar o Python: Baixe e instale a versão mais recente do Python.

Instalar Dependências: Abra o terminal (ou Prompt de Comando) e execute o seguinte comando:

pip install Pillow


Como Executar

O projeto consiste em um único arquivo principal: detectar_fungo.py.

Estrutura de Pastas: Certifique-se de que as seguintes pastas existam no mesmo diretório do arquivo Python. A aplicação as criará automaticamente se não existirem:

analisar/: Onde você deve colocar as novas imagens (.jpg ou .png) para análise.

relatorios_historico/: Onde os lotes processados e os relatórios .txt consolidados serão salvos.

Execução: Abra o terminal no diretório do projeto e execute:

python detectar_fungo.py


Funcionalidades da Aplicação

1. Menu Principal (StartPage)

Esta é a tela de boas-vindas e o hub de navegação.

Iniciar Análise de Lote: Navega para a Tela de Análise, onde o usuário pode carregar e revisar as imagens.

Ver Relatórios Históricos: Tenta abrir a pasta relatorios_historico/ no explorador de arquivos do sistema operacional, facilitando o acesso aos lotes já salvos.

Sair: Fecha a aplicação.

2. Tela de Análise (AnalysisPage)

Esta é a área de trabalho para revisão e tomada de decisão.

Elemento

Função

Imagem Principal

Exibe a imagem atual em um tamanho ampliado (até 750x750) para uma revisão detalhada.

Resultado Individual

Simula a classificação da IA para a imagem atual (e.g., "Fungo DETECTADO", "Risco Moderado", "Saudável") com cores de destaque.

Contaminação Individual

Exibe a porcentagem de probabilidade de contaminação da imagem atual.

Percentual do Lote

NOVO: Exibe a porcentagem consolidada de todas as imagens do lote classificadas como risco. Isso oferece uma visão geral imediata do estado de todo o lote.

< Anterior / Próxima >

Navega entre as imagens carregadas no lote atual.

Recarregar Novo Lote

Lê a pasta analisar/ novamente, carrega as novas imagens e inicia a simulação de análise.

Salvar Lote Analisado

Move todas as imagens da pasta analisar/ para uma subpasta datada em relatorios_historico/ e gera um relatório .txt consolidado com os resultados de cada imagem e o resumo do lote.

< Menu Principal

Retorna ao Menu Principal sem fechar o programa.

📐 Simulação de Análise

A função de análise (simular_analise) é atualmente uma simulação baseada no tamanho do arquivo.

Risco Alto: > 85% (Cor Vermelha)

Risco Moderado: > 70% (Cor Laranja)

Saudável: < 70% (Cor Verde)

Para integração futura: Esta função é o ponto de substituição onde um modelo real de TensorFlow (TENSORFLOW_MODEL = 'modelo/model_fungo_final.h5') seria carregado e usado para prever a contaminação real.
