# Assistente-de-Voz-Multi-Idiomas-Com-Whisper-e-ChatGPT

Relato do Projeto Desenvolvido

O presente trabalho foi desenvolvido a partir da base estrutural fornecida pelo curso, que apresentou o fluxo inicial de integração entre captura de áudio, reconhecimento de fala e geração de respostas com Inteligência Artificial. A partir desse modelo inicial, realizei adaptações, melhorias e diversos testes para aprofundar o funcionamento da aplicação e validar diferentes cenários de uso.

O projeto foi organizado em quatro etapas principais:

1. Gravação de Áudio

Inicialmente, utilizei a estrutura proposta pelo curso para realizar a captura de áudio via navegador, combinando Python com uma pequena integração em JavaScript.

A partir dessa base, fiz ajustes relacionados a testes de qualidade do áudio, tratamento de possíveis falhas de gravação e validação do formato dos arquivos, garantindo melhor compatibilidade com as etapas seguintes.

2. Reconhecimento de Fala (Whisper)

Na etapa de transcrição, utilizei o modelo Whisper para converter o áudio em texto. Com base no código inicial apresentado, realizei testes com diferentes entradas de voz, avaliando precisão, tempo de resposta e possíveis erros de interpretação.

Também explorei variações no idioma e na clareza do áudio, buscando entender os limites e a robustez da ferramenta.

3. Integração com a API do ChatGPT

Com o texto transcrito, implementei a comunicação com a API do ChatGPT para geração de respostas inteligentes.

Além da estrutura básica ensinada no curso, realizei testes variando prompts, estrutura de requisições e tratamento de respostas, analisando como pequenas alterações impactavam na qualidade e no estilo das respostas geradas.

Essa fase foi importante para compreender não apenas a integração técnica, mas também o comportamento do modelo em diferentes contextos.

4. Síntese de Voz (Text-to-Speech)

Na etapa final, utilizei o recurso de conversão de texto em fala (gTTS) para transformar a resposta gerada em áudio.

Foram realizados testes para validar a fluidez da voz sintetizada, tempo de geração e clareza da resposta final, fechando o ciclo completo da aplicação:

Voz → Texto → Processamento Inteligente → Texto → Voz

Aprendizados e Considerações

Embora o curso tenha fornecido a base técnica e estrutural do projeto, o processo de edição, adaptação e testes foi fundamental para consolidar o aprendizado.

Ao realizar modificações no código e testar diferentes cenários, pude compreender com maior profundidade o funcionamento das APIs, o fluxo de dados entre as etapas e os desafios práticos de uma aplicação baseada em inteligência artificial.

O trabalho não se limitou à reprodução do modelo apresentado, mas envolveu experimentação, validação e ajustes, demonstrando autonomia técnica e capacidade de aplicação prática dos conceitos aprendidos.
