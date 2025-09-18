# Arquitetura do Software

Este projeto foi desenvolvido seguindo os princípios de modularização e separação de responsabilidades, conforme exigido pela disciplina. A lógica de negócio foi separada da interface com o usuário, e as diferentes responsabilidades do sistema foram encapsuladas em classes de domínio distintas.

### Estrutura de Pastas

O repositório está organizado da seguinte forma:

* **`/` (Raiz):** Contém arquivos de documentação e configuração, como o `.gitignore` e o `README.md`.
* **`/data/`:** Armazena os arquivos de dados que o chatbot utiliza, como a base de conhecimento (`perguntas_respostas.json`) e estatísticas (`contagem_personalidades.json`).
* **`/src/`:** Contém todo o código-fonte do projeto, organizado em módulos Python.

### Descrição dos Módulos

Cada arquivo `.py` na pasta `src` representa um módulo com uma responsabilidade específica:

* **`main.py`:** É o ponto de entrada da aplicação. Sua única função é instanciar e executar a interface gráfica.

* **`chatbot_ui.py`:** Implementa toda a interface gráfica (GUI) com a qual o usuário interage. É responsável por exibir a conversa e capturar as entradas do usuário.

* **`chatbot_core.py`:** É o "cérebro" do chatbot. Ele orquestra as outras classes, gerenciando o fluxo da conversa e o estado da sessão (ex: se o bot está aguardando uma resposta para aprender).

* **`BaseConhecimento.py`:** É o especialista em dados. Sua única responsabilidade é ler os dados do arquivo JSON e fornecer um método para buscar respostas com base em palavras-chave.

* **`GerenciadorPersonalidades.py`:** Gerencia tudo relacionado às personalidades. Controla qual personalidade está ativa, permite a troca durante a execução e gerencia a contagem de uso persistente de cada uma.

* **`historico.py`:** Responsável por toda a manipulação do arquivo de histórico (`historico.txt`). Ele registra cada interação e é capaz de carregar as últimas conversas para exibição.

* **`Estatisticas.py`:** Coleta dados da sessão atual, como o número total de interações e a pergunta mais frequente, para a geração do relatório final.

* **`aprendizado.py`:** Contém a lógica para o modo de aprendizado. É responsável por salvar novas perguntas e respostas fornecidas pelo usuário em um arquivo separado.

* **`perguntas_frequentes.py`:** Módulo utilitário que registra a frequência de todas as perguntas para sugerir as mais feitas aos usuários.