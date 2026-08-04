# Resumo estruturado

## Módulo 1 — Fundamentos de Tecnologia e Introdução à Cibersegurança

* **Objetivo:** Fornecer o nivelamento técnico essencial em tecnologia e os fundamentos de segurança cibernética necessários para sustentar o aprendizado prático subsequente.
* **Principais Conceitos:** Pilares de tecnologia (sistemas operacionais Windows e Linux, redes de computadores, arquitetura de computadores e lógica de programação); conceitos básicos de criptografia (simétrica, assimétrica e hashing); noções de firewalls, IDS, IPS e proteção de redes em camadas; e estrutura de mercado e carreiras (White Hat, Blue Team, Red Team e SOC).
* **Conhecimentos Desenvolvidos:** Sintaxe de scripts e lógica de automação utilizando linguagens de programação (como Python, PHP e JavaScript); manipulação de terminais por meio de linhas de comando (PowerShell, CMD e terminais Linux); mapeamento de infraestrutura de redes locais (endereçamento IP, protocolos da pilha TCP/IP, roteamento, DNS, VPN e análise de tráfego); e entendimento da garantia de confidencialidade de dados e integridade por meio de algoritmos de hash e chaves criptográficas.

---

## Módulo 2 — Taxonomia de Ameaças e Riscos de Aplicações (Nivelamento Estratégico)

* **Objetivo:** Mapear de forma estratégica os riscos mais severos que afetam sistemas web e mobile, estabelecendo um vocabulário comum de ameaças para orientar a defesa e a conformidade de dados.
* **Principais Conceitos:** Riscos de segurança em aplicações web do OWASP Top 10 (como controle de acesso quebrado, falhas criptográficas, injeção, design inseguro, configurações incorretas e componentes vulneráveis); riscos de segurança móvel do OWASP Mobile Top 10 (como uso inadequado de credenciais, cadeia de suprimentos insegura e validação insuficiente de dados); e fraquezas de software (taxonomia CWE).
* **Conhecimentos Desenvolvidos:** Diferenciação teórica entre os riscos gerenciais de alto nível e as mitigações táticas em nível de código (AppSec); capacidade de priorizar investimentos e conformidades corporativas baseadas em frequência e severidade de ameaças reais; e estruturação de programas de privacidade de dados em alinhamento com regulações vigentes (como LGPD e GDPR).

---

## Módulo 3 — Segurança Prática na Entrada e Persistência de Dados (Código Defensivo I)

* **Objetivo:** Implementar controles rígidos de filtragem na entrada do sistema e neutralizar a renderização ou execução de payloads hostis tanto no banco de dados quanto no navegador do cliente.
* **Principais Conceitos:** Validação de entrada sintática e semântica (allowlists, expressões regulares e normalização Unicode); Prepared Statements (parameterized queries) contra injeções SQL; codificação e escape de dados de saída baseados em contexto (HTML, atributos HTML, JavaScript, CSS e URLs); sanitização de rich text (uso de bibliotecas como DOMPurify); e manipulação de propriedades nomeadas do navegador (vulnerabilidades de DOM Clobbering).
* **Conhecimentos Desenvolvidos:** Construção de regras de validação baseadas no significado do negócio e tamanho do payload, mitigando falhas como ataques de negação de serviço por expressões regulares (ReDoS); separação lógica estrita entre dados e comandos interpretados em bancos de dados relacionais; uso correto de sinks seguros no front-end para inserção de dados dinâmicos (como `textContent` em substituição ao perigoso `innerHTML`); e aplicação de flags isoladoras de namespaces para desviar colisões no interpretador DOM.

---

## Módulo 4 — Gerenciamento de Sessão, Identidade Stateless e Segredos (Código Defensivo II)

* **Objetivo:** Desenhar fluxos seguros de gerenciamento de sessão de usuário, estabelecer identidades digitais confiáveis e gerenciar segredos de infraestrutura de forma isolada.
* **Principais Conceitos:** Propriedades do Session ID (entropia mínima de 64 bits, comprimento, geração com CSPRNG e ocultação de nomes descriptivos de tecnologia); atributos de segurança em cookies (`Secure`, `HttpOnly`, `SameSite` e o uso dos prefixos de nome de cookie `__Host-` e `__Secure-`); autenticação stateless baseada em JWT (validação rígida de claims como `iss`, `aud`, `exp`, `nbf`, `jti`, assinaturas com chaves assimétricas e rejeição do algoritmo `none`); federação e delegação de identidades com OAuth 2.0 (fluxo de Authorization Code com PKCE contra code interception); e gerenciamento de segredos (secrets management).
* **Conhecimentos Desenvolvidos:** Proteção contra o sequestro de sessão (session hijacking), fixação de sessão e contornamento de autenticação por meio do descarte do fluxo de Implicit Grant; controle do ciclo de vida dos identificadores através de timeouts absolutos e ociosos obrigatórios; implementação de revogação de tokens JWT com denylists baseadas em identificadores de claims; e provisionamento e rotação automatizados de segredos na nuvem e em pipelines de CI/CD sem exposição nos arquivos do código-fonte.

---

## Módulo 5 — Controle de Acesso Baseado em Objetos, APIs e Segurança Lógica

* **Objetivo:** Proteger a lógica interna de negócios e os fluxos de dados das APIs REST contra contornamento de regras de acesso e manipulações sequenciais.
* **Principais Conceitos:** Engenharia de modelos de acesso (RBAC, ABAC e ReBAC); Insecure Direct Object References (IDOR/BOLA); segurança de APIs REST (restrição de métodos HTTP permitidos, validação estrita de Content-Types de requisições e respostas, tratamento genérico de erros); e integridade na lógica de negócios (re-derivação de valores críticos no servidor, estados de concorrência/race conditions, workflows explícitos).
* **Conhecimentos Desenvolvidos:** Implementação estrutural de validações em nível de banco de dados vinculando o objeto consultado diretamente à conta do usuário autenticado no escopo da sessão (ex.: uso de consultas contextualizadas); contenção de race conditions através de transações atômicas de banco de dados (row locks por meio de `SELECT ... FOR UPDATE`, conditional updates) e uso de chaves de idempotência; prevenção de bypass em etapas lógicas através de máquinas de estados finitos que bloqueiam chamadas a endpoints fora de ordem; e mascaramento de chaves lógicas diretas por meio de UUIDs ou hashes com salts no banco de dados.

---

## Módulo 6 — Garantia de Qualidade de Software, Arquiteturas Distribuídas e DevSecOps

* **Objetivo:** Consolidar a segurança de forma proativa integrando modelagem de ameaças no design arquitetural, revisões estritas de código e isolamento de microsserviços distribuídos.
* **Principais Conceitos:** Modelagem de Ameaças (Threat Modeling baseado no STRIDE); Revisão de Código Seguro (Secure Code Review por meio do rastreamento de fluxos de dados de fontes - sources - a sinks); testes automatizados de regressão de autorização integrada; e segurança em microsserviços (propriação de identidade confiável via estruturas de Passaporte assinadas de forma centralizada e mutual TLS).
* **Conhecimentos Desenvolvidos:** Antecipação sistemática de abusos e brechas de segurança no início do ciclo de desenvolvimento de software; auditoria manual do código-fonte focada em encontrar falhas lógicas e de contexto de negócios que escapam a scanners automáticos; configuração de testes de regressão automatizados de autorização em CI/CD para impedir a liberação de vulnerabilidades após refatorações no código; e desenho de tráfegos seguros leste-oeste (entre microsserviços) protegidos com mTLS e isolamento de PDP/PEP.

---

## Módulo 7 — Segurança de Aplicações de Inteligência Artificial e Pentest Profissional (Fronteira)

* **Objetivo:** Desenvolver capacidades práticas e profissionais para conduzir simulações de ataque reais e auditar as vulnerabilidades críticas que emergem do uso de ferramentas de Inteligência Artificial.
* **Principais Conceitos:** Falhas de segurança em sistemas baseados em IA (Row Level Security desconfigurado em backends automatizados, credenciais e chaves corporativas vazadas em prompts, negação de carteira / Denial of Wallet por falta de rate limiting em requisições de modelos); Pentest e simulação de adversários (fases de enumeração, análise de vulnerabilidades, uso de exploits e payloads para acesso remoto, pivoting de sub-redes e persistência em Active Directory); e trilhas profissionais de certificações de segurança ofensiva (eJPT, eCPPT, OSCP, eWPTX, CRTP e CRTO).
* **Conhecimentos Desenvolvidos:** Detecção e mitigação de vulnerabilidades lógicas e de autorização em softwares gerados aceleradamente por ferramentas de IA; aplicação de políticas de governança e estabelecimento de inventários sistemáticos de softwares desenvolvidos; condução prática de invasões autorizadas sob extrema pressão e exploração manual de sistemas em laboratórios realistas; e redação de relatórios executivos e relatórios técnicos detalhando trajetórias de invasão de rede e remediações.
