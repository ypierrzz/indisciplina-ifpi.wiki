# Documento de Visão: Módulo de Indisciplina IFPI

## 1. Escopo do Projeto

Este projeto propõe um módulo integrado ao SUAP para padronizar, registrar e acompanhar ocorrências disciplinares de alunos no IFPI. A coordenação concentra o controle do processo, enquanto professores, setores pedagógicos, diretorias e responsáveis legais acessam apenas as partes que lhes cabem. 
O sistema substitui a tramitação manual por um fluxo digital único, com histórico completo e comunicação formal.

## 2. Problema

O processo disciplinar no IFPI é despadronizado: cada setor registra e encaminha ocorrências de um jeito. Isso cria retrabalho, demora e sensação de injustiça, porque casos parecidos acabam recebendo tratamentos diferentes. Além disso, o histórico do aluno fica disperso, sem linha do tempo clara, e a coordenação perde tempo tentando juntar informações, documentos e assinaturas. Quando a comunicação com responsáveis chega tarde, a confiança no processo cai e aumentam os conflitos e contestações.

### 2.1 Instrução do Problema

| **O problema é** | **Descrevendo o problema** |
| --- | --- |
| Hoje o processo disciplinar não segue um padrão único. Cada setor registra, encaminha e decide de um jeito, e isso vira retrabalho e sensação de injustiça. |As ocorrências chegam e são tratadas de formas diferentes dependendo de quem recebe e de onde passam. Falta um roteiro institucional claro: uns documentam muito, outros quase nada; uns encaminham rápido, outros travam. No fim, a coordenação precisa “remendar” o processo, juntando informações soltas para tentar dar coerência ao caso. |
| **O que acontece** | **Descrever o que afeta, quem afeta** |
| O professor relata a situação de uma forma, a coordenação lança no SUAP com outro formato, e os setores seguintes pedem documentos ou passos diferentes. Cada ocorrência vira um improviso novo. | Isso pesa direto na coordenação e nos professores, que perdem tempo refazendo registro e correndo atrás de informação. Afeta também a equipe pedagógica e a direção, que recebem casos incompletos ou fora de ordem. Pais/responsáveis ficam confusos porque recebem versões diferentes do mesmo fato, e o aluno sente que o tratamento muda conforme o setor. |
| **O impacto do problema é** | **Que prejuízo causa** |
| A falta de padrão enfraquece o processo, atrasa decisões e abre margem para contestação. | A escola passa imagem de desorganização e injustiça. Medidas disciplinares ficam frágeis porque não há histórico claro e único. Isso desgasta a relação com a família, aumenta conflitos em reuniões e pode até anular providências por falta de registro correto e rastreável. |
| **Uma solução seria** | **Descreva a sua solução** | 
| Implantar um módulo disciplinar padronizado, integrado ao SUAP, para organizar todo o fluxo. | A ideia central é criar, dentro do SUAP, uma ferramenta de gestão disciplinar que unifique e formalize o tratamento de ocorrências, eliminando soluções ad hoc. O ponto de partida seria um formulário eletrônico padrão, preenchido por docentes ou servidores, contendo informações essenciais (data, hora, local, turma, aluno, descrição do fato, testemunhas e provas), assegurando a consistência dos relatos. Após o registro, o sistema orientaria a classificação da ocorrência (leve, média ou grave), conforme as normas do IFPI, através de opções predefinidas para evitar divergências. A ocorrência então seguiria um fluxo digital sequencial, com atribuições claras: a coordenação analisa e pode pedir mais informações, o setor pedagógico ou de assistência estudantil emite pareceres educativos, e a direção atua apenas em casos graves. Cada fase teria um checklist obrigatório e prazos, impedindo que setores ignorem etapas ou adotem práticas não padronizadas; atrasos geram alertas automáticos para a coordenação. O sistema também criaria documentos oficiais em PDF (advertências, termos de ciência, relatórios e decisões), preenchidos automaticamente com os dados do registro, garantindo uniformidade. Todo o histórico disciplinar seria armazenado em uma linha do tempo por aluno e turma, acessível por diferentes perfis, facilitando decisões futuras embasadas em dados consistentes. Na comunicação com as famílias, o sistema enviaria notificações formais aos responsáveis, logo após a validação da coordenação, por canais oficiais (e-mail, WhatsApp institucional ou ambos), registrando o recebimento com data e hora; em caso de ausência de resposta, o sistema permite novas tentativas e registra a impossibilidade de contato. Por fim, o sistema manteria um registro detalhado de todas as ações (quem registrou, alterou, encaminhou e decidiu), assegurando a rastreabilidade e protegendo a instituição em eventuais contestações. Dessa forma, o IFPI terá um processo disciplinar unificado, ágil, justo e documentado, reduzindo a burocracia e aumentando a segurança institucional. | 

---

### 2.2 Problemas a serem resolvidos

| Problema | Descrição |
|---|---|
| Despadronização do processo disciplinar | Cada setor registra e encaminha ocorrências de um jeito. Isso faz casos parecidos terem tratamentos diferentes, gera sensação de injustiça e obriga a coordenação a ajustar o processo no meio do caminho. |
| Retrabalho e sobrecarga da coordenação | Sem padrão único, muitas ocorrências chegam incompletas ou fora do formato esperado. A coordenação perde tempo pedindo complemento, reescrevendo relatos e reorganizando documentação. |
| Tramitação lenta e sem controle claro | O fluxo passa por vários setores sem roteiro oficial e sem prazos definidos. Isso causa demora, casos parados e dificuldade de saber em que etapa cada ocorrência está. |
| Histórico disciplinar disperso e pouco rastreável | Informações ficam espalhadas em papel, e-mail ou anotações. Sem uma linha do tempo única, decisões futuras ficam frágeis e o campus perde força para sustentar medidas em caso de contestação. |

---

## 3. Descrição das Partes Interessadas e dos Usuários

O módulo de indisciplina envolve vários participantes do processo escolar. Cada um tem responsabilidades bem definidas dentro de um fluxo disciplinar único, evitando interpretações diferentes e garantindo que toda ocorrência siga o mesmo caminho institucional.

---

### 3.1 Resumo das partes interessadas

| Nome | Descrição | Função |
|---|---|---|
| Docentes / Servidores | São quem presencia ou identifica a conduta inadequada no dia a dia. Precisam de um meio oficial para registrar o fato sem ambiguidade. | Abrir ocorrências no padrão do sistema, anexar evidências e fornecer relato objetivo para dar base ao processo. |
| Coordenação de Curso / Setor Disciplinar | Centro do processo disciplinar. Hoje sofre com retrabalho por falta de padrão entre setores. | Revisar e validar registros, enquadrar a ocorrência conforme regimento, encaminhar para os setores corretos e garantir que o fluxo siga sem falhas. |
| Setores Pedagógicos e de Apoio (Pedagógico, Assistência Estudantil, CAEE/NAPNE quando houver) | Atuam quando o caso exige orientação educativa, mediação ou acompanhamento contínuo. | Emitir parecer pedagógico, propor medidas educativas, registrar acompanhamento e orientar a coordenação em situações específicas. |
| Diretoria de Ensino | Responsável por zelar pelo cumprimento das normas acadêmicas e disciplinares. | Avaliar ocorrências encaminhadas, registrar parecer institucional e autorizar medidas conforme o regimento. |
| Diretoria Geral | Instância final em casos graves que precisam de decisão superior. | Deliberar sobre sanções previstas para ocorrências graves, com base no histórico completo e na tramitação registrada no módulo. |
| Pais / Responsáveis Legais | Precisam ser informados com clareza e dentro do prazo, para participar do processo educativo do aluno. | Receber notificação oficial, tomar ciência formal do ocorrido e responder quando houver convocação institucional. |
| Aluno | Envolvido diretamente na ocorrência, devendo ter acesso controlado ao que a instituição permitir. | Visualizar orientações e decisões autorizadas, acompanhando o processo sem acesso a partes restritas. |

---

### 3.2 Resumo dos usuários

| Nome | Descrição |
|---|---|
| Coordenação | Usuário principal do módulo. Controla o fluxo completo das ocorrências, desde a validação até o encerramento. |
| Docentes / Servidores | Usuários registradores. Inserem ocorrências no formulário padrão e acompanham o andamento do que abriram. |
| Setores Pedagógicos e de Apoio | Usuários de análise educativa. Consultam casos encaminhados e inserem pareceres e registros de acompanhamento. |
| Diretorias (Ensino e Geral) | Usuários decisores. Acessam histórico e documentos para deliberar medidas conforme o regimento. |
| Pais / Responsáveis | Usuários externos com acesso limitado. Apenas recebem notificações, consultam o resumo autorizado e confirmam ciência. |
| Aluno | Usuário com acesso restrito de leitura, somente ao conteúdo liberado pela instituição. |



---
## 4. Visão Geral do Produto

O produto será um módulo disciplinar integrado ao SUAP com a finalidade de **padronizar todo o tratamento de ocorrências** no IFPI. A proposta é transformar um processo hoje desigual e improvisado em um fluxo único, rastreável e justo, garantindo que casos semelhantes sejam registrados e encaminhados do mesmo jeito, com histórico claro e documentação oficial gerada pelo sistema.

---

### 4.1 Perspectiva do Produto

O módulo nasce para organizar o que já existe no regimento institucional, sem inventar regra nova. Seu papel é dar **ordem, unidade e transparência** ao processo disciplinar: registro completo na origem, etapas definidas por setor, prazos controlados, documentação única e comunicação formal com responsáveis. Com isso, a coordenação deixa de refazer trabalho, os setores recebem casos consistentes e a instituição passa a ter segurança para decidir e sustentar qualquer medida aplicada.

---

### 4.2 Resumo dos Recursos

O sistema contará com recursos que garantem padrão e controle do início ao fim: formulário único de ocorrência com classificação guiada por gravidade, tramitação digital por etapas obrigatórias, checklists por tipo de infração, controle de prazos com alertas automáticos, geração de documentos oficiais em PDF no modelo institucional, histórico disciplinar em linha do tempo por aluno e por turma, notificação formal aos responsáveis com confirmação de ciência, e logs de auditoria para registrar todas as ações realizadas. Esses recursos asseguram um processo uniforme, rápido e comprovável, reduzindo retrabalho e evitando interpretações diferentes entre setores.

---
## 5. Recursos do Produto (Funcionalidades)

| Recursos | Descrição |
|---|---|
| Registrar ocorrência padronizada | Docentes/servidores registram o fato em um formulário único, com campos obrigatórios (data, local, turma, relato objetivo, envolvidos, testemunhas e anexos). Isso evita versões soltas e garante que toda ocorrência nasça no mesmo padrão. |
| Classificar gravidade conforme regimento | No ato do registro, o sistema guia a classificação (leve/média/grave) com base no regimento do IFPI, reduzindo interpretações diferentes entre setores. |
| Validar e complementar ocorrência | A coordenação revisa o registro, pode solicitar ajustes ao registrador e só então libera a ocorrência para seguir no fluxo oficial. |
| Tramitar por etapas obrigatórias | A ocorrência percorre um caminho digital definido (professor > coordenação > pedagógico/apoio > direção, quando cabível), sem pular setores e sem “atalhos” fora do padrão. |
| Checklist por tipo de infração | Cada categoria de ocorrência já traz as etapas mínimas e documentos exigidos. O sistema impede avanço se o obrigatório não estiver completo. |
| Controle de prazos e alertas | Cada etapa tem prazo máximo. Se um setor atrasar, o sistema notifica a coordenação e registra o motivo do atraso. |
| Gerar documentos oficiais em PDF | O módulo cria automaticamente advertência, termo de ciência, relatório de encaminhamento e decisão final, todos no modelo institucional, prontos para assinatura digital. |
| Notificar responsáveis legalmente | Responsáveis recebem aviso formal pelos canais instituídos pelo campus (ex.: e-mail/WhatsApp), com resumo autorizado da ocorrência e convocação quando necessária. |
| Confirmar ciência do responsável | O responsável registra no sistema que tomou conhecimento do caso, com data e hora, deixando prova formal e evitando alegação de “não fui avisado”. |
| Histórico disciplinar em linha do tempo | O sistema mantém o histórico completo do aluno e da turma, organizado por período, facilitando decisões consistentes em casos recorrentes. |
| Relatórios gerenciais simples | Gera relatórios por aluno, turma, tipo de infração e período, ajudando a gestão a identificar padrões e agir de forma preventiva. |
| Logs de auditoria e perfis de acesso | Toda ação fica registrada (quem criou, alterou, encaminhou e decidiu). O acesso é por perfil, garantindo segurança e conformidade. |
| Registro educativo prévio (ocorrência leve) | Permite registrar orientações e advertências leves antes de virar punição formal, mostrando que a instituição tentou corrigir o comportamento de forma pedagógica. |

---

## 6. Casos de Uso

A seção a seguir apresenta os casos de uso do módulo disciplinar, mostrando como cada ator interage com o sistema dentro de um fluxo único e padronizado. 

### 6.1 Diagrama de Casos de Uso

<img width="790" height="322" alt="casodeuso1 drawio" src="https://github.com/user-attachments/assets/6a93ae1f-dfd1-4a18-9189-b757fff6e713" />

***


### 6.2 Fluxos de Caso de Uso

O fluxo começa quando o **professor/servidor registra a ocorrência padronizada** no sistema, descrevendo o fato de forma objetiva e anexando o que for necessário. Em seguida, ainda na origem, a ocorrência é **classificada quanto ao grau** (leve, média ou grave) conforme o regimento, para que o caso já entre no padrão correto. Depois disso, a **coordenação recebe o registro**, revisa as informações e dá andamento ao processo, colocando a ocorrência para **tramitar por etapas** dentro do módulo, seguindo a ordem institucional definida (coordenação > pedagógico/apoio > diretorias, quando cabível). Durante a tramitação, o sistema **gera o documento oficial em PDF** no modelo do campus, mantendo a mesma estrutura para todo tipo de caso. Com o documento formal pronto e o fluxo em andamento, a coordenação **notifica os responsáveis**, enviando o aviso pelos canais institucionais e registrando essa comunicação no sistema. Ao receber a notificação, o responsável acessa o módulo e **confirma ciência da ocorrência**, ficando registrada data e hora dessa confirmação, o que garante prova formal de que a família foi informada. Nos casos em que a gravidade exige decisão superior, a ocorrência chega às diretorias, que consultam o registro e o **histórico disciplinar** do aluno para manter coerência com situações anteriores; a partir disso, a direção competente **delibera a medida disciplinar** prevista no regimento e **assina o documento oficial** dentro do sistema. Concluídas as etapas e registrada a decisão final, a coordenação **encerra a ocorrência**, deixando todo o processo arquivado no histórico do aluno e disponível para consulta futura conforme permissão de acesso.

## 7. Restrições

O módulo será pensado para funcionar dentro da realidade do IFPI e das limitações do SUAP. Como a proposta é padronizar o processo disciplinar, o sistema precisa ser simples, rápido e confiável, evitando qualquer coisa que complique o fluxo ou gere novas divergências entre setores.

---

### 7.1 Restrições de Design

A interface deve ser direta e padronizada, com os mesmos campos e etapas para todos os usuários. Cada perfil verá apenas o que é necessário para sua função, evitando acesso indevido e interpretações fora do padrão institucional. A confirmação de ciência do responsável precisa ficar evidente e fácil de usar, inclusive em celular, pois é um ponto essencial do processo.

---

### 7.2 Restrições de Segurança

O sistema lidará com dados sensíveis de estudantes, portanto deve seguir a LGPD. O acesso será feito por CPF/SIAPE e senha, com perfis bem definidos (docente, coordenação, pedagógico, direção, responsável e aluno). Todas as ações relevantes precisam ficar registradas em logs de auditoria (quem fez, quando fez e o que alterou), garantindo rastreabilidade e proteção institucional em caso de contestação.

---

### 7.3 Restrições de Metodologia (Processos e Ferramentas)

O desenvolvimento deve manter documentação clara e contínua do projeto, com requisitos e fluxos alinhados ao regimento interno do IFPI, pois a padronização depende disso. A implementação deve priorizar tecnologias simples e estáveis, compatíveis com o ecossistema SUAP, evitando soluções complexas que atrasem a entrega ou dificultem manutenção futura.

---

## 8. Fluxo do Processo

O fluxo começa com o docente/servidor registrando a ocorrência no formulário padronizado do sistema, já classificando a gravidade conforme o regimento. Em seguida, a coordenação valida o registro e, se necessário, solicita complemento para garantir que o caso siga completo e dentro do padrão. Após validada, a ocorrência tramita digitalmente pelas etapas institucionais obrigatórias; quando houver necessidade educativa, a equipe pedagógica/apoio registra parecer e orientação. Nos casos graves previstos no regimento, a ocorrência chega às diretorias, que consultam o histórico disciplinar e deliberam a medida adequada, assinando o documento oficial gerado pelo módulo. Em paralelo, os responsáveis são notificados formalmente e confirmam ciência no sistema, ficando registrada a prova de comunicação. Com todas as etapas concluídas e a decisão registrada, a coordenação encerra a ocorrência, mantendo o histórico completo e uniforme para futuras análises.
