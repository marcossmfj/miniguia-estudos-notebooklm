# 🧠 Segundo Cérebro: Cybersecurity & AI Safety
## Miniguia de Estudos Baseado na Profª Dawn Song (UC Berkeley)

Este repositório contém o projeto prático desenvolvido para o desafio da **DIO**, aplicando conceitos de aprendizagem ativa, curadoria de fontes e engenharia de prompts utilizando o **NotebookLM**.

---

## 🎯 Contexto e Objetivos

### Assunto de Interesse
A intersecção entre **Ciência de Dados**, **Inteligência Artificial** e **Cibersegurança**, com foco na subárea de *Cybersecurity Data Science (CSDS)* e *AI Safety*.

### Objetivos de Estudo
* Construir uma base de conhecimento dinâmica e interconectada focada na intersecção entre Ciência de Dados, Inteligência Artificial e Cibersegurança.
* Compreender os riscos de segurança inerentes aos modelos de Machine Learning e LLMs (como ataques adversários e vazamento de dados).
* Mapear as metodologias de defesa automatizada e raciocínio formal propostas pela Profª Dawn Song.

---

## 🔬 Pilares de Estudo (A Visão de Dawn Song)
O desenvolvimento deste cérebro digital orbita em torno de três frentes críticas pesquisadas pela autora:
1. **Segurança de Modelos (AI Safety & Adversarial ML):** Como os atacantes exploram falhas em algoritmos de Machine Learning (envenenamento de dados, ataques adversários) e como construir defesas robustas.
2. **Privacidade e Confidencialidade (Privacy-Preserving AI):** Técnicas para garantir que os dados de treino não vazem e que os modelos operem de forma segura no mundo real (ex: privacidade diferencial).
3. **Automação da Defesa (Agentic AI & Formal Verification):** O uso de IA generativa e raciocínio formal para auditar códigos, descobrir vulnerabilidades e corrigir falhas de forma autônoma.

---

## 📚 Curadoria de Fontes (NotebookLM)

As seguintes fontes de texto, áudio e vídeo foram selecionadas e processadas ativamente no NotebookLM para a extração do conhecimento:

### 🎥 Fontes de Vídeos e Palestras (YouTube)
* **Towards Building Safe and Secure Agentic AI:** Palestra focada em segurança de agentes autônomos de IA e nas vulnerabilidades de memória e ferramentas.
  🔗 [Assistir no YouTube](https://www.youtube.com/watch?v=-Syz57anccc)
* **Sociotechnical Approach to Safe AI Future:** Apresentação no Alignment Workshop abordando políticas de segurança baseadas em evidências.
  🔗 [Assistir no YouTube](https://www.youtube.com/watch?v=IuElQIRRw3s)
* **Challenges for AI Safety in Adversarial Settings:** Palestra técnica detalhando como os modelos de IA se comportam sob cenários de ataques adversários reais.
  🔗 [Assistir no YouTube](https://www.youtube.com/watch?v=blALLmPomRM)
* **Repositório Central Berkeley RDI:** Portal oficial do centro que ela co-dirige, agregando aulas públicas e painéis gravados.
  🔗 [Acessar Publicações e Vídeos RDI](https://rdi.berkeley.edu/publications)

### 🎙️ Fontes de Áudio e Podcasts
* **ACM ByteCast (Episódio 79):** Entrevista aprofundada com Dawn Song discutindo sua trajetória e segurança em Agentic AI.
  🔗 [Ouvir no ACM Learning Center](https://learning.acm.org/bytecast/ep79-dawn-song)
* **Entrevista no Podbean:** Discussões e insights estratégicos conduzidos sobre o ecossistema de segurança e privacidade.
  🔗 [Ouvir no Podbean](https://www.podbean.com/ep/pb-4mavd-19f6643)

### 📑 Fontes de Texto (Artigos Científicos)
* **"Formal Reasoning Meets LLMs: Toward AI for Mathematics and Verification" (2026):** Estudo sobre o uso de LLMs para auditoria e verificação matemática de código de software.
  🔗 [Acessar via DBLP / ACM](https://dblp.org/rec/journals/cacm/YangPHLLCS26)
* **"The False Promise of Imitating Proprietary Language Models" (2024):** Artigo que desmistifica a segurança de modelos abertos treinados via imitação.
  🔗 [Acessar via OpenReview](https://openreview.net/forum?id=9v96CZpX9g)
* **"The Secret Sharer: Evaluating and Testing Unintended Memorization" (2018):** Paper seminal focado em provar matematicamente o vazamento de dados sensíveis em redes neurais.
  🔗 [Buscar no Google Scholar](https://scholar.google.com/scholar?q=The+Secret+Sharer+Evaluating+and+Testing+Unintended+Memorization)

---

## 🧪 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Para extrair o melhor conhecimento no NotebookLM, foram realizados testes iterativos de prompts:

* **Tentativa 1 (Prompt Genérico):** *"Me resuma o que a Dawn Song fala sobre segurança."*
  * **Resultado:** Resposta superficial, misturando segurança de rede tradicional com IA.
  * **Lição:** O modelo precisava de delimitação de escopo e contexto.
* **Tentativa 2 (Prompt Estruturado):** *"Com base estritamente nos artigos fornecidos (The Secret Sharer e The False Promise), explique textualmente como ocorre o vazamento de dados confidenciais pelo modelo..."*
  * **Resultado:** Resposta ultra precisa, separando o conceito de memorização involuntária do problema de métricas infladas.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumos Estruturados do Assunto
* **Segurança Adversária (Adversarial ML):** Modelos de Machine Learning possuem vulnerabilidades matemáticas onde pequenas perturbações nos dados de entrada podem induzir o sistema a erros catastróficos.
* **Privacidade e Memorização Involuntária:** Redes neurais profundas tendem a agir como "gravadores", salvando dados sensíveis presentes na base de treino.
* **Sistemas de Agentes (Agentic AI):** A automação moderna exige que agentes tomem decisões baseadas em dados, mas se as ferramentas forem manipuladas, o fluxo de cibersegurança falha.

### 2. Glossário de Conceitos-Chave
* **Cybersecurity Data Science (CSDS):** Campo focado no uso de análise de dados e ML para prever e mitigar ameaças cibernéticas.
* **Data Poisoning (Envenenamento de Dados):** Ataque que consiste em injetar dados maliciosos na base de treinamento para manipular o comportamento do modelo.
* **Formal Verification (Verificação Formal):** Uso de métodos matemáticos rigorosos para provar que um software se comporta exatamente como o esperado.

### 3. Prompts Reutilizáveis para Revisões Futuras
* *"Extraia a hipótese principal, a metodologia de testes adversários e as limitações apontadas pelos autores no documento fornecido, estruturando em tópicos curtos."*
* *"Com base nos conceitos de Data Poisoning e Memorização Involuntária extraídos deste caderno, crie 3 perguntas de múltipla escolha com gabarito comentado para testar meu conhecimento."*

---
💡 *Diretriz de Ouro: "Não estude a IA apenas como uma ferramenta de automação, mas sim como um sistema complexo que precisa ser auditado, protegido e verificado matematicamente."*
