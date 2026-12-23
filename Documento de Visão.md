# **Documento de Visão — Sistema de Gestão de Demandas e Chamados (TechCorp)**
## **1. Contexto, Problema e Público**
A **TechCorp** é uma consultoria de tecnologia enxuta (cerca de **25 funcionários internos**, além de prestadores **PJs** para análise e desenvolvimento de sistemas) que atua no atendimento de demandas e está expandindo sua atuação para novos serviços de TI.

**Problema atual:** A equipe de suporte **N1** é formada por profissionais iniciantes, o que gera falhas na organização e na hierarquização/priorização dos chamados. Com isso, demandas urgentes não têm sua prioridade respeitada, causando insatisfação nos clientes e dificuldade de delegação entre a equipe interna e os prestadores externos.

**Público e Stakeholders:**

- **Equipe N1 / Colaboradores Internos:** Ponto inicial de contato; abrem chamados, registram o que foi tratado com o cliente e acompanham a fila.

- **Analistas e Desenvolvedores PJs (Equipe Externa):** Recebem demandas delegadas, executam a solução técnica e registram o andamento.

- **Clientes:** Solicitam suporte, acompanham o retorno das suas demandas e avaliam o serviço prestado.

- **Gestão / Diretoria TechCorp:** Monitora prazos, qualidade do atendimento e oportunidades de expandir novos serviços.
## **2. Fase do Ciclo de Vida**
O **sistema** encontra-se na fase de **Desenvolvimento / Introdução (MVP)**, pois está sendo projetado agora para organizar a operação interna. *(Por outro lado, a empresa* ***TechCorp*** *já atua de forma consolidada no mercado prestando serviços aos clientes e investindo na expansão para Análise e Desenvolvimento de Sistemas.)*

- **Evidência 1:** Necessidade de estruturar processos básicos que hoje falham na triagem do N1 e na comunicação entre equipes internas e externas.

- **Evidência 2:** Expansão recente do portfólio da empresa para novos serviços de tecnologia, exigindo uma base digital escalável.
## **3. Objetivos e Requisitos de Negócio (RN)**
- **RN01 — Reduzir** os atrasos e erros de priorização em chamados urgentes por meio da padronização da triagem do suporte N1.

- **RN02 — Aumentar** a satisfação dos clientes garantindo transparência, retorno ágil e facilidade de uso para quem não domina tecnologia.

- **RN03 — Centralizar** o atendimento e a comunicação entre equipe interna, PJs e clientes para sustentar a evolução dos colaboradores e a expansão de novos serviços (Análise e Desenvolvimento).
## **4. Requisitos Funcionais (RF)**
*Vinculados ao RN01 (Priorização e Triagem):*

- **RF01:** O sistema deve permitir que o N1 (ou cliente) abra chamados informando descrição, categoria e nível de prioridade (*Baixa, Média, Alta, Crítica*).

- **RF02:** O sistema deve permitir a atribuição e o redirecionamento de chamados entre colaboradores internos e prestadores PJs.

*Vinculados ao RN02 (Satisfação e Retorno):*

- **RF03:** O sistema deve permitir que o cliente acompanhe o status do chamado e receba retorno formal sobre o serviço prestado.

- **RF04:** O sistema deve disponibilizar uma área ou link na tela inicial para divulgar e solicitar outros serviços oferecidos pela TechCorp.

*Vinculados ao RN03 (Comunicação e Centralização):*

- **RF05:** O sistema deve permitir a troca de mensagens e comentários centralizados entre equipe interna, equipe externa (PJs) e clientes dentro de cada chamado.

- **RF06:** O sistema deve registrar o histórico completo de ações e soluções aplicadas em cada demanda para consulta e treinamento da equipe.
## **5. Requisitos Não-Funcionais (RNF)**
- **RNF01 (Segurança):** O sistema deve exigir autenticação com senha criptografada e controle de permissão por perfil (*N1, PJ, Cliente, Gestor*), garantindo sigilo dos dados.

- **RNF02 (Disponibilidade):** A aplicação deve estar disponível **24 horas por dia, 7 dias por semana** (meta de 99% de uptime).

- **RNF03 (Desempenho):** As telas de abertura, listagem e busca de chamados devem carregar em até **2 segundos**, mantendo estabilidade a cada nova atualização.

- **RNF04 (Usabilidade):** A interface deve ser simples, intuitiva e acessível para clientes e usuários com baixo conhecimento técnico.
## **6. Análise de Criticidade**
- **Requisito de Negócio mais crítico — RN01 (Reduzir erros de priorização):** Como o maior problema atual da TechCorp é a equipe N1 iniciante não respeitar demandas urgentes, falhar aqui gera perda direta de clientes e prejudica a reputação da empresa.

- **Requisito Funcional mais crítico — RF01 (Abertura e priorização de chamados):** Sem um registro estruturado logo na entrada com categoria e prioridade claras, nenhuma das outras etapas (delegação para PJs, comunicação ou métricas) funciona.

- **Requisito Não-Funcional mais crítico — RNF04 (Usabilidade):** Como o sistema será usado tanto por técnicos quanto por clientes que não são da área de tecnologia, uma interface confusa faria as pessoas voltarem a usar WhatsApp ou e-mail, invalidando o projeto — além de atrapalhar a promoção de novos serviços e indicações.
## **7. Visão de Futuro (Ajuste de Estratégia no Ciclo de Vida)**
Na fase atual de **Desenvolvimento / Introdução**, a estratégia de requisitos prioriza o essencial para o sistema funcionar com segurança e clareza (abrir, priorizar, delegar e responder chamados). Quando o sistema avançar para a fase de **Maturidade** — com maior volume de clientes, PJs e contratos —, o foco dos requisitos passará a ser **UX/UI refinada**, automações de triagem para apoiar o N1, métricas avançadas de retenção e recursos de vitrine na tela inicial para impulsionar a venda de novos serviços e indicações.
