# Funcionalidades Detalhadas

O Chatbot Cariri Turismo foi desenvolvido com um conjunto de funcionalidades robustas para garantir uma experiência de usuário rica e um sistema de fácil manutenção, conforme os requisitos do projeto.

### 1. Sistema de Personalidades Dinâmicas

O chatbot possui três estilos de resposta distintos: 
* *O Guia Turístico (formal e padrão)* - Para uma experiência de fácil compreensão, completa e padronizada. 
* *O Cabra Arretado (regional e cômico)* - Para uma experiência engraçada, divertida e com contato com o diálogo nordestino.
* *Guia Aperreado (pontual e direto)* - Para uma experiência rápida e pontual para quem já é familiarizado com a região.
 
O conteúdo da informação permanece o mesmo, mas a forma de se expressar é alterada.

* **Seleção e Troca:** O usuário começa com a personalidade Guia Turístico por padrão e pode escolher trocá-la a qualquer momento durante a execução digitando o comando "mudar".
* **Contagem Persistente:** O sistema mantém um contador de quantas vezes cada personalidade foi usada. Essa contagem é salva em um arquivo JSON, garantindo que os dados persistam entre as sessões.

### 2. Base de Conhecimento e Respostas Variadas

* **Base de Conhecimento Externa:** Todas as perguntas e respostas são carregadas a partir de um arquivo `perguntas_respostas.json`. A busca pelas respostas é feita através da identificação de palavras-chave na entrada do usuário.
* **Respostas Aleatórias:** Para uma mesma pergunta, o chatbot está preparado para sortear uma resposta entre múltiplas variações salvas, tornando a conversa menos repetitiva e mais natural.

### 3. Histórico de Conversas

* **Registro Completo:** Todas as interações válidas (pergunta do usuário e resposta do bot) são salvas em um arquivo de log chamado `historico.txt`.
* **Exibição Inicial:** Ao iniciar uma nova sessão, o chatbot exibe as últimas 5 interações do histórico, dando contexto ao usuário.

### 4. Modo de Aprendizagem

Quando o chatbot não reconhece uma pergunta, ele entra em modo de aprendizagem.
* **Interação com o Usuário:** O sistema solicita ao usuário que forneça uma resposta apropriada para a pergunta que não foi entendida.
* **Persistência do Aprendizado:** A nova pergunta e a resposta fornecida pelo usuário são salvas em um arquivo separado (`aprendizado.txt`), permitindo uma futura expansão da base de conhecimento.
* **Sistema de Notificação:** Loren ipsum


### 5. Estatísticas e Relatório Final

Ao final de cada sessão, um relatório consolidado é gerado (`relatorio.txt`). Este relatório inclui:
* O número total de interações daquela sessão.
* A pergunta que foi feita com mais frequência na sessão.
* A contagem acumulada de uso para cada uma das personalidades.