# Engenharia de Prompts

## Etapa 1 — Pesquisa Inicial e Construção da Metodologia

### Experimento 1 — Identificação da Estrutura Inicial de Conhecimento

#### Objetivo

Verificar como o NotebookLM organiza os assuntos presentes nas fontes carregadas e identificar se é capaz de estruturar uma visão geral da área de Segurança da Informação antes de aprofundar os estudos.

---

#### Prompt

> Analise todas as fontes carregadas. Não explique o conteúdo ainda. Apenas identifique quais grandes áreas de conhecimento elas abordam e como elas se complementam para formar um plano de estudos em Segurança da Informação.

---

#### Resultado obtido

O NotebookLM organizou os conteúdos em cinco grandes áreas:

* Fundamentos e Base Tecnológica;
* Segurança Ofensiva (Red Team / Pentest);
* Segurança Defensiva (Blue Team);
* Segurança de Aplicações (Application Security);
* Governança, Riscos e Compliance (GRC).

Além disso, propôs uma sequência lógica de aprendizagem, iniciando pelos fundamentos, passando por Segurança Ofensiva e Defensiva, avançando para especializações e concluindo com aspectos de governança e gestão.

---

#### Observações

Durante a resposta, o NotebookLM apresentou alguns assuntos que inicialmente não eram esperados com base apenas nas fontes selecionadas, como SIEM, SOAR, Threat Hunting, Cloud Security, LGPD e ISO 27001.

Entretanto, como as fontes utilizadas incluem vídeos, esses assuntos podem ter sido abordados durante as explicações dos autores, mesmo não estando explicitamente descritos nos títulos ou nas descrições das referências.

Além disso, o NotebookLM apresentou diversas citações numeradas ao longo da resposta, indicando que essas informações podem estar fundamentadas nas fontes carregadas.

Por esse motivo, nesta etapa não é possível concluir se esses conteúdos foram obtidos exclusivamente das fontes ou se houve complementação pelo conhecimento interno do modelo.

---

#### Conclusão

A primeira interação demonstrou que o NotebookLM consegue organizar as fontes em uma estrutura lógica de aprendizado.

No entanto, antes de utilizar essa estrutura como base para os estudos, torna-se necessário verificar como cada área foi construída e quais fontes sustentam cada uma das classificações apresentadas.

A próxima interação terá como objetivo validar essa organização, solicitando que o NotebookLM justifique cada área utilizando exclusivamente as fontes carregadas.

### Experimento 2 — Validação da Organização do Conhecimento

#### Hipótese

Após organizar as fontes em cinco grandes áreas de conhecimento, surgiu a necessidade de verificar se essa estrutura realmente era sustentada pelas fontes carregadas ou se havia influência de conhecimento externo do modelo.

---

#### Objetivo

Validar como o NotebookLM justificou a organização das áreas de conhecimento, identificando quais fontes foram utilizadas e quais ideias centrais fundamentaram cada agrupamento.

---

#### Prompt

> Para cada uma das cinco grandes áreas que você identificou, indique exatamente quais fontes sustentam essa classificação e explique por que elas foram agrupadas dessa maneira.
>
> Utilize exclusivamente as fontes carregadas no NotebookLM. Não use conhecimento externo.
>
> Organize a resposta por área e, em cada uma, informe:
>
> 1. Nome da área;
> 2. Fontes que sustentam essa classificação;
> 3. Trechos ou ideias centrais encontrados nas fontes;
> 4. Justificativa para o agrupamento.

---

#### Resultado

O NotebookLM respondeu organizando cada uma das cinco áreas de conhecimento de forma estruturada.

Para cada área, apresentou:

* As fontes utilizadas como referência;
* As principais ideias encontradas em cada material;
* A justificativa para o agrupamento dos conteúdos.

Entre as áreas identificadas estavam:

* Fundamentos e Base Tecnológica;
* Segurança Ofensiva;
* Segurança Defensiva;
* Segurança de Aplicações;
* Governança, Riscos e Compliance (GRC).

Além disso, a resposta apresentou exemplos específicos extraídos das fontes, relacionando cada conceito ao respectivo agrupamento.

---

#### Análise

A resposta demonstrou que o NotebookLM não apenas agrupou os assuntos, mas também explicou o motivo da classificação e indicou quais fontes sustentavam cada decisão.

Isso aumentou significativamente a confiança na organização inicial proposta pelo modelo.

Entretanto, como algumas das fontes utilizadas são vídeos, não é possível confirmar apenas pela resposta se todos os conceitos citados foram extraídos literalmente das fontes ou se parte deles foi sintetizada a partir das explicações presentes nos vídeos.

Essa característica deve ser considerada durante as próximas etapas da pesquisa, principalmente ao utilizar vídeos como base documental.

---

#### Conclusão

O experimento confirmou que o NotebookLM é capaz de justificar sua organização do conhecimento utilizando as próprias fontes carregadas, fornecendo uma visão estruturada e relacionando os conteúdos entre si.

Além disso, ficou evidente que o modelo consegue realizar uma curadoria inicial das informações, identificando conexões entre diferentes materiais e organizando-os em uma sequência lógica de aprendizagem.

---

#### Próximo experimento

Identificar quais temas importantes para uma formação completa em Segurança Ofensiva ainda não estão contemplados pelas fontes atuais e definir quais novas referências deverão ser incorporadas ao NotebookLM para complementar a base de estudos.

### Experimento 3 — Identificação de Lacunas na Base de Conhecimento

#### Hipótese

As fontes atualmente carregadas fornecem uma boa visão introdutória sobre Segurança da Informação, Segurança Ofensiva e Segurança de aplicações desenvolvidas com Inteligência Artificial. Entretanto, espera-se que ainda existam lacunas importantes para a construção de uma trilha de estudos completa.

---

#### Objetivo

Identificar quais conhecimentos ainda não estão contemplados pelas fontes atuais e compreender quais tipos de materiais seriam necessários para complementar a base de estudos.

---

#### Prompt

> Considere exclusivamente as fontes atualmente carregadas neste NotebookLM.
>
> Analise a cobertura de conhecimento oferecida por elas e identifique quais assuntos importantes ainda não estão contemplados para formar uma trilha completa de estudos em:
>
> * Segurança da Informação;
> * Segurança Ofensiva (Red Team / Pentest);
> * Segurança de Aplicações (Application Security);
> * Segurança de aplicações desenvolvidas com Inteligência Artificial.
>
> Para cada lacuna encontrada, informe:
>
> 1. O assunto que está faltando;
> 2. Por que esse assunto é importante;
> 3. Em qual momento da trilha de estudos ele deveria ser aprendido;
> 4. Que tipo de fonte seria mais adequada para complementar esse tema (documentação oficial, artigo técnico, livro, laboratório prático, vídeo etc.).
>
> Não utilize conhecimento externo para afirmar que determinado assunto está presente nas fontes. Baseie sua análise exclusivamente nos materiais carregados.

---

#### Resultado

O NotebookLM identificou diversas lacunas relevantes nas quatro áreas analisadas.

Além de listar os temas que ainda não estavam contemplados pelas fontes atuais, a resposta apresentou, para cada um deles:

* A justificativa da importância do assunto;
* O momento mais adequado para estudá-lo dentro da trilha de aprendizagem;
* O tipo de material recomendado para complementar o estudo.

As lacunas foram organizadas de maneira estruturada, permitindo visualizar quais conhecimentos ainda precisariam ser incorporados para transformar o NotebookLM em uma base de estudos mais completa.

---

#### Análise

Até este experimento, o NotebookLM havia sido utilizado principalmente para organizar e relacionar os conteúdos existentes.

Nesta etapa, seu papel mudou significativamente.

Em vez de apenas sintetizar informações, o NotebookLM passou a atuar como uma ferramenta de curadoria de conhecimento, identificando limitações da base atual e sugerindo caminhos para sua evolução.

Essa mudança demonstrou que a ferramenta pode auxiliar não apenas na consulta às fontes carregadas, mas também no planejamento de futuras pesquisas e na expansão organizada da biblioteca de estudos.

---

#### Conclusão

O experimento confirmou que o NotebookLM pode ser utilizado para identificar lacunas de conhecimento de forma estruturada, auxiliando na construção de uma trilha de estudos progressiva.

As informações obtidas servirão como base para selecionar novas referências e ampliar a qualidade da biblioteca utilizada durante o restante do projeto.

---

#### Próximo experimento

Refinar a curadoria das novas fontes sugeridas pelo NotebookLM, buscando recomendações mais objetivas, priorizadas e alinhadas aos objetivos específicos deste projeto.

### Experimento 4 — Refinamento da Curadoria de Fontes

#### Hipótese

Ao fornecer um contexto mais detalhado e critérios específicos para seleção das fontes, espera-se que o NotebookLM produza recomendações mais organizadas, justificadas e alinhadas aos objetivos do projeto.

---

#### Objetivo

Obter uma lista priorizada de novas fontes capazes de complementar a base de estudos existente, indicando sua relevância, momento ideal de utilização e contribuição para preencher as lacunas identificadas anteriormente.

---

#### Prompt

> Após analisar as lacunas identificadas anteriormente, considere que o objetivo deste NotebookLM é construir uma base de estudos sólida sobre Segurança da Informação, Segurança Ofensiva, Segurança de Aplicações e Segurança de aplicações desenvolvidas com Inteligência Artificial.
>
> Se você pudesse escolher apenas dez novas fontes para complementar este NotebookLM, quais escolheria?
>
> Priorize, sempre que possível, materiais reconhecidos pelo mercado, seguindo esta ordem:
>
> 1. Documentações oficiais;
> 2. Frameworks e padrões reconhecidos internacionalmente;
> 3. Laboratórios práticos;
> 4. Guias técnicos;
> 5. Livros;
> 6. Artigos técnicos;
> 7. Vídeos.
>
> Para cada fonte, informe:
>
> * Nome da fonte;
> * Organização ou autor responsável;
> * Categoria da fonte;
> * Por que ela é importante;
> * Quais lacunas ela ajuda a preencher;
> * Em que momento da trilha de estudos ela deve ser adicionada.
>
> Organize as recomendações em ordem de prioridade, começando pelas fontes que trarão maior impacto para complementar a base atual de conhecimento.

---

#### Resultado

O NotebookLM apresentou uma lista priorizada de dez novas fontes, contemplando documentações oficiais, frameworks reconhecidos internacionalmente, laboratórios práticos e guias técnicos.

Diferentemente da resposta obtida anteriormente, cada recomendação passou a apresentar informações complementares, como:

* Organização responsável;
* Categoria da fonte;
* Justificativa da importância;
* Momento ideal da trilha de estudos para sua utilização;
* Lacunas que a fonte ajudaria a preencher.

Essa organização tornou as recomendações significativamente mais objetivas e úteis para o planejamento da evolução da biblioteca de estudos.

---

#### Análise

O refinamento do prompt teve impacto direto na qualidade da resposta.

Ao definir claramente o objetivo do NotebookLM, estabelecer critérios de priorização e solicitar uma estrutura padronizada para cada recomendação, o modelo deixou de apenas listar fontes e passou a justificar tecnicamente cada escolha.

Esse experimento evidenciou que pequenas melhorias na elaboração do prompt podem produzir respostas mais completas, organizadas e alinhadas ao contexto da pesquisa.

---

#### Conclusão

O experimento confirmou que fornecer contexto, restrições e critérios específicos melhora significativamente a qualidade das respostas produzidas pelo NotebookLM.

Além de recomendar novas referências, o modelo passou a contextualizar o papel de cada fonte dentro da trilha de aprendizagem, facilitando o planejamento da expansão da base de conhecimento e tornando o processo de curadoria mais consistente.

---

#### Próximo experimento

Definir uma estratégia incremental para incorporação das novas fontes ao NotebookLM, estabelecendo uma ordem de prioridade que maximize o ganho de conhecimento a cada nova referência adicionada.

### Experimento 5 — Definição da Estratégia de Evolução da Biblioteca

#### Hipótese

Após identificar as lacunas existentes e selecionar novas fontes para complementá-las, espera-se que seja possível definir uma estratégia de evolução da biblioteca, organizando a incorporação dos materiais de forma progressiva e coerente com a trilha de aprendizagem.

---

#### Objetivo

Definir uma estratégia para expandir a base de conhecimento do NotebookLM, priorizando a inclusão gradual de novas fontes e organizando sua utilização em fases de aprendizagem.

---

#### Prompt

> Considere todo o contexto deste NotebookLM, incluindo:
>
> * As fontes inicialmente carregadas;
> * As lacunas identificadas anteriormente;
> * As dez novas fontes recomendadas.
>
> O objetivo deste NotebookLM é se tornar uma base de estudos completa sobre:
>
> * Segurança da Informação;
> * Segurança Ofensiva;
> * Segurança de Aplicações;
> * Segurança de aplicações desenvolvidas com Inteligência Artificial.
>
> Sabendo que o NotebookLM possui limitações na quantidade de fontes e que o aprendizado deve acontecer de forma progressiva, proponha uma estratégia para expandir esta biblioteca.
>
> Não quero apenas uma lista de fontes.
>
> Quero um plano de evolução da base de conhecimento.
>
> Organize sua resposta em fases.
>
> Para cada fase, informe:
>
> 1. Objetivo da fase;
> 2. Quais fontes devem ser adicionadas;
> 3. Por que essas fontes entram nesse momento;
> 4. Quais conhecimentos novos serão incorporados;
> 5. Quais lacunas deixam de existir após essa etapa.
>
> Ao final, apresente um panorama mostrando como a biblioteca evolui desde uma base introdutória até uma biblioteca de referência para estudos avançados em Segurança da Informação.

---

#### Resultado

O NotebookLM deixou de apenas recomendar novas fontes e passou a estruturar uma estratégia completa para evolução da biblioteca.

A resposta foi organizada em três fases progressivas:

* **Fase 1:** fortalecimento da base técnica, programação segura, segurança de aplicações web e governança;
* **Fase 2:** aprofundamento em Segurança Ofensiva, Segurança Defensiva, resposta a incidentes e desenvolvimento seguro;
* **Fase 3:** especialização em Segurança de Inteligência Artificial, resiliência organizacional e continuidade de negócios.

Além disso, ao final da resposta, foi apresentado um panorama demonstrando como a biblioteca evoluiria desde um conjunto inicial de materiais introdutórios até uma base de referência para estudos avançados.

---

#### Análise

Diferentemente dos experimentos anteriores, o NotebookLM deixou de atuar apenas como uma ferramenta de organização e curadoria de conteúdo.

Nesta etapa, passou a atuar como um planejador da evolução da base de conhecimento, estabelecendo uma sequência lógica para incorporação das novas fontes e justificando a função de cada uma dentro da trilha de aprendizagem.

A organização em fases tornou o processo de expansão mais consistente, evitando a simples acumulação de materiais e favorecendo uma construção progressiva do conhecimento.

Esse experimento demonstrou que, quando o contexto do projeto é bem definido e o objetivo da pesquisa é claramente especificado, o NotebookLM consegue produzir não apenas recomendações, mas também estratégias de estudo e crescimento da biblioteca.

---

#### Conclusão

O experimento confirmou que o NotebookLM pode ser utilizado como uma ferramenta de planejamento da evolução de uma base de conhecimento.

Mais do que indicar novas referências, o modelo foi capaz de definir uma sequência lógica para sua incorporação, relacionando cada conjunto de fontes às competências que seriam desenvolvidas em cada etapa da aprendizagem.

Com isso, encerra-se a fase de engenharia de prompts deste projeto, estabelecendo uma metodologia que poderá orientar a expansão contínua da biblioteca durante as próximas etapas.

---

#### Próxima etapa

Iniciar a implementação da Fase 1 da estratégia proposta, pesquisando, documentando e incorporando as primeiras fontes oficiais ao NotebookLM para ampliar a base de conhecimento.

### Experimento 6 — Investigação da OWASP Cheat Sheet Series

#### Objetivo

Compreender a estrutura da documentação da OWASP antes de adicionar novas fontes ao NotebookLM.

#### Processo

Foram analisados:

* Página inicial da OWASP Cheat Sheet Series;
* Índice Top 10;
* OWASP Top 10 2021 — A01: Broken Access Control;
* Authorization Cheat Sheet.

#### Descobertas

##### Estrutura da biblioteca

A OWASP Cheat Sheet Series não é um curso nem uma sequência de leitura.

Ela é uma biblioteca de documentação técnica organizada por assuntos relacionados à Segurança de Aplicações.

A navegação pode ser realizada por diferentes índices, tais como:

* Alfabético;
* OWASP Top 10;
* ASVS;
* MASVS;
* Proactive Controls.

##### Estrutura do OWASP Top 10

O OWASP Top 10 funciona como um guia de conscientização.

Cada categoria apresenta:

* visão geral;
* descrição;
* formas de prevenção;
* cenários de ataque;
* referências;
* CWEs relacionados.

##### Estrutura dos Cheat Sheets

Os Cheat Sheets possuem caráter técnico e são direcionados principalmente a desenvolvedores.

Em geral, apresentam:

* introdução;
* recomendações;
* boas práticas;
* exemplos;
* testes;
* referências.

#### Conclusão

Foi identificado que existe uma relação hierárquica entre os projetos.

OWASP Top 10

↓

explica o risco

↓

OWASP Cheat Sheet Series

↓

explica como implementar a proteção.

Essa organização será utilizada como base para a curadoria das próximas fontes.

#### Decisão metodológica

A OWASP Cheat Sheet Series não será adicionada integralmente ao NotebookLM.

Os Cheat Sheets serão incorporados de forma incremental, acompanhando a evolução da trilha de estudos.

Cada nova fonte deverá complementar um tema já existente no NotebookLM, evitando acúmulo de documentação sem contexto.

## Etapa 2 — Construção e Validação da Biblioteca

Concluída a etapa de pesquisa e definição da metodologia, inicia-se a fase prática do projeto.

Até este momento, o foco esteve na compreensão do comportamento do NotebookLM, na validação de diferentes estratégias de pesquisa e na definição de uma metodologia para expansão da base de conhecimento. Os experimentos realizados permitiram identificar como a ferramenta organiza informações, relaciona conteúdos, aponta lacunas, recomenda novas referências e auxilia na curadoria de fontes.

Com essa metodologia estabelecida, o objetivo do projeto passa a ser sua aplicação prática.

Nesta etapa, o foco deixa de ser a elaboração de novos prompts e passa a ser a construção da biblioteca de estudos. As atividades concentram-se na incorporação de novas fontes, na validação da qualidade da base de conhecimento e na avaliação de como essas novas referências influenciam a capacidade do NotebookLM de organizar, relacionar e recuperar informações.

A partir deste ponto, cada implementação representa uma evolução da biblioteca, permitindo validar continuamente sua cobertura, organização e consistência.

### Implementação 1 — Expansão Inicial da Biblioteca

#### Objetivo

Aplicar a metodologia definida na Etapa 1 para ampliar a base de conhecimento do NotebookLM utilizando fontes oficiais e reconhecidas pela comunidade de Segurança da Informação.

#### Ação realizada

Foi utilizada a funcionalidade de pesquisa do NotebookLM para localizar, analisar e recomendar novas fontes relacionadas aos objetivos da biblioteca. Com base nessa pesquisa, foram incorporadas 26 novas fontes, abrangendo documentações oficiais, frameworks, laboratórios práticos e guias técnicos.

#### Resultado

A biblioteca passou a contar com uma base de conhecimento significativamente mais abrangente, permitindo que as próximas validações fossem realizadas considerando um conjunto maior de referências, em vez de documentos isolados.

#### Decisão

A partir desta implementação, a evolução da biblioteca será validada por meio de análises sobre o conjunto completo de fontes, avaliando aspectos como cobertura dos temas, organização, redundâncias, qualidade das respostas e sequência de estudo proposta pelo NotebookLM.

### Implementação 2 — Organização da Biblioteca

#### Objetivo

Validar se o conjunto de fontes incorporadas poderia ser organizado em uma trilha de estudos lógica e progressiva.

#### Ação realizada

Foi solicitada ao NotebookLM uma análise da biblioteca completa, com o objetivo de organizar as fontes em módulos de estudo, definir uma sequência de aprendizado e identificar as competências desenvolvidas em cada etapa.

#### Resultado

O NotebookLM organizou a biblioteca em sete módulos de estudo, estruturados de forma progressiva, iniciando pelos fundamentos da tecnologia e da cibersegurança, avançando por segurança de aplicações, desenvolvimento seguro, APIs, DevSecOps e finalizando com segurança aplicada à Inteligência Artificial e certificações ofensivas.

Também foram identificadas as dependências entre os módulos e as competências desenvolvidas em cada etapa, permitindo transformar a biblioteca em uma trilha estruturada de aprendizagem.

#### Decisão

A organização proposta será utilizada como base para a elaboração do miniguia de estudos e para a sequência de aprendizado adotada neste projeto.
