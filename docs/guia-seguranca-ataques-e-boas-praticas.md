# Segurança da Informação: Tipos de Ataques, Defesas e Boas Práticas

Este guia complementa o relatório da Avaliação Formadora IV e serve como material de referência sobre as principais categorias de ataques cibernéticos, as formas de se proteger contra cada uma delas e as boas práticas recomendadas ao projetar e construir sistemas e aplicativos seguros.

> **Nota:** este documento tem finalidade educativa e defensiva. Os exemplos citados são genéricos e amplamente conhecidos em qualquer material introdutório de segurança da informação, servindo apenas para ilustrar conceitos — não há aqui código de exploração funcional nem instruções operacionais de ataque.

## Sumário

1. [Malware](#1-malware)
2. [Phishing e Engenharia Social](#2-phishing-e-engenharia-social)
3. [Ataques de Rede](#3-ataques-de-rede)
4. [Negação de Serviço (DoS/DDoS)](#4-negação-de-serviço-dosddos)
5. [Ataques a Aplicações Web](#5-ataques-a-aplicações-web)
6. [Ataques a Credenciais](#6-ataques-a-credenciais)
7. [Exploração de Vulnerabilidades e Cadeia de Suprimentos](#7-exploração-de-vulnerabilidades-e-cadeia-de-suprimentos)
8. [Ameaças Internas (Insider Threats)](#8-ameaças-internas-insider-threats)
9. [Ameaças Persistentes Avançadas (APT)](#9-ameaças-persistentes-avançadas-apt)
10. [Boas Práticas Gerais para Construção de Sistemas Seguros](#10-boas-práticas-gerais-para-construção-de-sistemas-seguros)
11. [Referências](#referências)

---

## 1. Malware

Malware (software malicioso) é qualquer programa criado para danificar, espionar ou obter acesso não autorizado a um sistema.

- **Vírus** — código que se anexa a arquivos legítimos e se replica quando o arquivo é executado, podendo corromper ou destruir dados.
- **Worms** — se propagam automaticamente por redes, sem precisar de um arquivo hospedeiro, explorando vulnerabilidades para se replicar.
- **Trojans (cavalos de troia)** — se disfarçam de programas legítimos para induzir o usuário a instalá-los, abrindo uma porta de entrada para o invasor.
- **Ransomware** — criptografa os arquivos da vítima e exige pagamento de resgate para restaurar o acesso.
- **Spyware** — coleta informações da vítima (senhas, hábitos de navegação, dados pessoais) sem o seu conhecimento.
- **Adware** — exibe publicidade indesejada e, em casos mais graves, rastreia o comportamento do usuário.
- **Rootkits** — se ocultam profundamente no sistema operacional para manter acesso persistente e dificultar a detecção.

**Como se proteger:**
- Manter antivírus/EDR atualizado em todos os dispositivos.
- Aplicar atualizações de sistema operacional e aplicativos regularmente (patch management).
- Restringir permissões de instalação e execução de programas não autorizados.
- Manter backups offline e testados regularmente (essencial contra ransomware).
- Evitar a execução de arquivos de fontes não confiáveis ou anexos não solicitados.

## 2. Phishing e Engenharia Social

Ataques que exploram a confiança ou o erro humano, em vez de falhas técnicas, para obter credenciais, dados ou acesso a sistemas.

- **Phishing** — e-mails ou mensagens fraudulentas que se passam por uma fonte confiável para induzir a vítima a clicar em links maliciosos ou informar dados sensíveis.
- **Spear phishing** — versão direcionada do phishing, personalizada para uma pessoa ou organização específica, geralmente após pesquisa sobre a vítima.
- **Vishing e smishing** — variações do phishing realizadas por chamada de voz (vishing) ou SMS (smishing).
- **Pretexting** — o atacante cria uma história falsa (pretexto) para convencer a vítima a fornecer informações ou executar uma ação.
- **Baiting** — uso de uma “isca” (como um pendrive “perdido”) para induzir a vítima a comprometer o próprio sistema.

**Como se proteger:**
- Treinamento e conscientização periódica dos usuários sobre sinais de fraude (urgência excessiva, erros de português, remetentes suspeitos, links encurtados).
- Verificação de remetente e domínio antes de clicar em links ou abrir anexos.
- Autenticação multifator (MFA), que reduz o impacto mesmo que uma senha seja roubada.
- Filtros de e-mail e soluções anti-phishing corporativas.
- Política clara de verificação para solicitações sensíveis (ex.: confirmar por outro canal antes de transferências financeiras).

## 3. Ataques de Rede

- **Man-in-the-Middle (MITM)** — o atacante se posiciona entre duas partes em comunicação, interceptando ou alterando os dados trocados sem que ambas percebam.
- **DNS spoofing / ARP spoofing** — manipulação de respostas DNS ou tabelas ARP para redirecionar o tráfego da vítima para um destino controlado pelo atacante.
- **Sniffing de pacotes** — captura de tráfego de rede não criptografado para extrair informações sensíveis.

**Como se proteger:**
- Uso obrigatório de HTTPS/TLS em todas as comunicações.
- Certificate pinning em aplicativos móveis sensíveis (ex.: apps financeiros).
- Evitar redes Wi-Fi públicas não confiáveis para transações sensíveis, ou usar VPN.
- Segmentação de rede e monitoramento de tráfego anômalo.
- Desabilitar protocolos antigos e inseguros (ex.: HTTP simples, Telnet).

## 4. Negação de Serviço (DoS/DDoS)

Ataques que visam tornar um sistema, serviço ou rede indisponível, sobrecarregando-o com tráfego ou requisições — no caso do DDoS (Distributed Denial of Service), originadas de múltiplas fontes simultaneamente, muitas vezes por meio de redes de dispositivos comprometidos (botnets).

**Como se proteger:**
- Uso de serviços de mitigação de DDoS e CDNs com proteção integrada.
- Limitação de taxa de requisições (rate limiting) e captchas em endpoints críticos.
- Arquitetura escalável e redundante (auto scaling, balanceamento de carga).
- Monitoramento constante de tráfego para identificar picos anômalos rapidamente.
- Planos de resposta a incidentes e continuidade de negócio bem definidos.

## 5. Ataques a Aplicações Web

- **SQL Injection** — inserção de comandos SQL maliciosos em campos de entrada não validados, podendo expor ou manipular todo o banco de dados (ex. didático clássico: um campo de login que aceita literalmente qualquer condição sempre verdadeira por falta de validação).
- **Cross-Site Scripting (XSS)** — injeção de scripts maliciosos em páginas visualizadas por outros usuários, podendo roubar sessões ou cookies.
- **Cross-Site Request Forgery (CSRF)** — induz o navegador de uma vítima autenticada a executar uma ação indesejada em outro site sem o seu consentimento.
- **Command Injection** — execução de comandos arbitrários no sistema operacional do servidor através de entradas não validadas.
- **Path Traversal** — manipulação de caminhos de arquivo para acessar diretórios ou arquivos fora da pasta permitida pela aplicação.
- **Server-Side Request Forgery (SSRF)** — força o servidor a realizar requisições para destinos internos ou não autorizados.

**Como se proteger:**
- Uso de consultas parametrizadas (prepared statements) — nunca concatenar entrada do usuário diretamente em comandos SQL.
- Validação e sanitização de toda entrada do usuário, tanto no front-end quanto no back-end.
- Escaping/encoding adequado de saída (essencial contra XSS).
- Tokens anti-CSRF em formulários e operações sensíveis.
- Princípio do menor privilégio para contas de banco de dados e processos do servidor.
- Testes automatizados de segurança (SAST/DAST) integrados à esteira de CI/CD.
- Seguir o OWASP Top 10 como referência mínima de revisão.

## 6. Ataques a Credenciais

- **Força bruta** — tentativas sistemáticas de adivinhar senhas testando múltiplas combinações.
- **Credential stuffing** — uso de listas de credenciais vazadas em outros serviços, explorando a reutilização de senhas pelos usuários.
- **Password spraying** — tentativa de poucas senhas comuns contra muitas contas diferentes, evitando bloqueios por tentativa excessiva em uma única conta.

**Como se proteger:**
- Autenticação multifator (MFA) em todas as contas relevantes.
- Política de senhas fortes, combinada com bloqueio progressivo após tentativas falhas.
- Monitoramento de logins suspeitos (geolocalização incomum, múltiplas tentativas).
- Verificação de credenciais vazadas (ex.: integração com bases de dados de vazamentos conhecidos).
- Uso de gerenciadores de senha e desestímulo à reutilização de senhas entre serviços.

## 7. Exploração de Vulnerabilidades e Cadeia de Suprimentos

- **Exploits e vulnerabilidades zero-day** — exploração de falhas de segurança ainda desconhecidas ou sem correção disponível pelo fornecedor.
- **Escalonamento de privilégios (privilege escalation)** — técnica usada após um acesso inicial limitado para obter permissões mais altas no sistema.
- **Ataques à cadeia de suprimentos (supply chain attacks)** — comprometimento de bibliotecas, dependências ou fornecedores de software para distribuir código malicioso indiretamente.

**Como se proteger:**
- Gestão contínua de patches e atualizações de segurança.
- Inventário e auditoria de dependências de terceiros (SBOM — Software Bill of Materials).
- Verificação de integridade e procedência de pacotes/bibliotecas antes de adotá-los.
- Segmentação de privilégios e contas de serviço com permissões mínimas necessárias.
- Monitoramento contínuo de vulnerabilidades conhecidas (CVE) nas dependências do projeto.

## 8. Ameaças Internas (Insider Threats)

Riscos originados de pessoas com acesso legítimo ao sistema — funcionários, ex-funcionários, fornecedores ou parceiros — que, de forma intencional ou acidental, comprometem a segurança da informação.

**Como se proteger:**
- Controle de acesso baseado em função (RBAC) e revisão periódica de permissões.
- Revogação imediata de acessos no desligamento de colaboradores.
- Monitoramento e auditoria de ações em sistemas críticos.
- Segregação de funções para operações sensíveis (nenhuma pessoa deve concentrar controle total isoladamente).
- Cultura organizacional de segurança e canais de denúncia confidenciais.

## 9. Ameaças Persistentes Avançadas (APT)

Campanhas de ataque sofisticadas, geralmente conduzidas por grupos bem financiados, que combinam múltiplas técnicas (phishing direcionado, malware customizado, exploração de vulnerabilidades) para obter acesso prolongado e discreto a uma rede, com o objetivo de espionagem ou sabotagem de longo prazo.

**Como se proteger:**
- Defesa em profundidade (múltiplas camadas de proteção, não apenas perímetro).
- Segmentação de rede para limitar movimento lateral em caso de comprometimento.
- Detecção de anomalias comportamentais (EDR/XDR, SIEM).
- Plano de resposta a incidentes testado regularmente (simulações/tabletop exercises).
- Threat intelligence para acompanhar táticas e indicadores de comprometimento conhecidos.

## 10. Boas Práticas Gerais para Construção de Sistemas Seguros

Independentemente do tipo específico de ameaça, um conjunto de práticas reduz significativamente a superfície de ataque de qualquer sistema:

- **Privacy/Security by design** — pensar em segurança e privacidade desde a concepção do sistema, não como uma etapa posterior.
- **Princípio do menor privilégio** — usuários, processos e serviços devem ter apenas as permissões mínimas necessárias para sua função.
- **Defesa em profundidade** — combinar múltiplas camadas de proteção (rede, aplicação, dados, monitoramento), de forma que a falha de uma camada não comprometa todo o sistema.
- **Validação rigorosa de entradas** — nunca confiar em dados vindos do cliente; validar tipo, formato e tamanho em todas as camadas.
- **Autenticação forte e MFA** — sempre que possível, exigir múltiplos fatores de autenticação, especialmente em operações sensíveis.
- **Criptografia em trânsito e em repouso** — uso de TLS para comunicação e criptografia de dados sensíveis armazenados (ex.: tokenização de dados de pagamento).
- **Gestão segura de sessões** — tokens com expiração adequada, invalidação no logout e proteção contra fixação/roubo de sessão.
- **Gestão de patches e dependências** — atualizar bibliotecas, frameworks e sistemas operacionais regularmente, monitorando vulnerabilidades conhecidas.
- **Logging e monitoramento contínuo** — registrar eventos relevantes de segurança e revisar logs para identificar comportamento anômalo rapidamente.
- **Backups regulares e testados** — garantir que cópias de segurança existam, estejam isoladas da rede principal e sejam restauráveis na prática.
- **Testes de segurança no ciclo de desenvolvimento** — code review, SAST/DAST e testes de penetração antes de colocar sistemas em produção.
- **Plano de resposta a incidentes** — ter processos definidos para identificar, conter, comunicar e remediar incidentes de segurança rapidamente.
- **Conformidade legal e regulatória** — alinhar práticas de segurança às exigências da LGPD e demais normas aplicáveis, com encarregado de dados e processos de atendimento aos titulares.
- **Cultura de segurança** — treinar continuamente equipes de desenvolvimento e usuários finais, pois grande parte dos incidentes ainda decorre de erro humano.

## Referências

- OWASP Foundation. *OWASP Top 10*. Disponível em: https://owasp.org
- NIST. *Cybersecurity Framework (CSF)*. Disponível em: https://www.nist.gov/cyberframework
- CERT.br. *Cartilha de Segurança para Internet*. Disponível em: https://cartilha.cert.br
- ABNT NBR ISO/IEC 27001:2022 e ABNT NBR ISO/IEC 27002:2022 — Sistemas de gestão da segurança da informação.
- BRASIL. Lei nº 13.709/2018 — Lei Geral de Proteção de Dados Pessoais (LGPD).
