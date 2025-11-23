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

## 2.2 Problemas a serem resolvidos

| Problema | Descrição |
|---|---|
| Despadronização do processo disciplinar | Cada setor registra e encaminha ocorrências de um jeito. Isso faz casos parecidos terem tratamentos diferentes, gera sensação de injustiça e obriga a coordenação a ajustar o processo no meio do caminho. |
| Retrabalho e sobrecarga da coordenação | Sem padrão único, muitas ocorrências chegam incompletas ou fora do formato esperado. A coordenação perde tempo pedindo complemento, reescrevendo relatos e reorganizando documentação. |
| Tramitação lenta e sem controle claro | O fluxo passa por vários setores sem roteiro oficial e sem prazos definidos. Isso causa demora, casos parados e dificuldade de saber em que etapa cada ocorrência está. |
| Histórico disciplinar disperso e pouco rastreável | Informações ficam espalhadas em papel, e-mail ou anotações. Sem uma linha do tempo única, decisões futuras ficam frágeis e o campus perde força para sustentar medidas em caso de contestação. |

---

## 3. Descrição da Parte Interessada e do Usuário

As principais partes interessadas no projeto são:

* **Instituição (IFPI):** Espera padronizar o registro de indisciplina, ter dados centralizados para relatórios e reduzir o tempo gasto com burocracia.
* **Equipe Pedagógica (Servidores):** Busca uma ferramenta ágil para registrar ocorrências, consultar históricos e formalizar o processo de forma rápida, eliminando a papelada.
* **Corpo Discente (Alunos):** Deseja transparência sobre seus registros e o andamento das medidas aplicadas.
* **Pais e Responsáveis:** Querem ser notificados e ter um canal oficial para acompanhar a vida acadêmica e disciplinar dos filhos.

### 3.1 Resumo das partes interessadas

| Usuário | Descrição (Função no sistema) |
| :--- | :--- |
| **Professor** | Registra a ocorrência inicial e descreve o que aconteceu. |
| **Coordenação** | Avalia o caso registrado pelo professor e define a medida disciplinar ou pedagógica. |
| **Direção** | Assina o relatório final (digital ou fisicamente) e confirma a decisão. Tem visão gerencial. |
| **Aluno** | Visualiza seu próprio histórico de ocorrências e as medidas aplicadas. |
| **Responsável** | Acompanha as ocorrências do aluno sob sua responsabilidade e confirma a ciência dos fatos. |

---
### 3.2 Resumo dos Usúarios

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

## 4. Visão Geral do Produto

### 4.1 Perspectiva do Produto

O sistema será um **módulo interno do SUAP**. Ele utilizará a base de dados existente do SUAP para autenticação (login e senha) e para consumir dados já cadastrados de alunos, turmas, servidores e responsáveis.

Tudo funcionará online, com a opção de gerar relatórios oficiais em PDF (com cabeçalho do IFPI) e espaço para assinaturas, caso a impressão seja necessária.

### 4.2 Resumo dos Recursos

O módulo permitirá o **registro rápido** de ocorrências pelos professores, gerando um **histórico centralizado** por aluno. O sistema emitirá **relatórios em PDF** padronizados para assinatura e enviará **notificações automáticas** aos pais, que poderão **confirmar a ciência** da ocorrência diretamente pela plataforma.

---

## 5. Recursos do Produto (Funcionalidades)

| Recurso | Descrição |
| :--- | :--- |
| **Registro de Ocorrência** | Cadastro rápido da ocorrência (selecionando aluno, turma, data, tipo de indisciplina e descrição curta). |
| **Histórico do Aluno** | Geração automática de um histórico centralizado por aluno, listando todas as ocorrências e medidas. |
| **Geração de Relatório** | Emissão de um relatório formal em PDF (padrão IFPI) com os detalhes do caso e campos para assinatura. |
| **Sistema de Notificação** | Envio de notificação (via SUAP ou e-mail) para o aluno e o responsável quando uma nova ocorrência for registrada ou atualizada. |
| **Contador de Reincidência**| O sistema contabiliza automaticamente a reincidência de ocorrências para um mesmo aluno. |
| **Dashboard (Painel)** | Exibição de um painel simples com estatísticas (ex: ocorrências por turma ou por tipo). |
| **Confirmação de Ciência** | Disponibiliza um campo (checkbox ou botão) para o responsável marcar que está ciente da ocorrência. |
| **Verificação de Documento** | Inclusão de um QR Code único no relatório PDF para verificação digital da autenticidade do documento. |

---

## 6. Casos de Uso

### 6.1 Diagramas de Casos de Uso


### 6.2 Fluxos de Caso de Uso

* As telas devem ser simples, intuitivas e fáceis de usar, seguindo a identidade visual padrão do SUAP.
* O relatório final gerado deve ser em formato A4, seguindo o padrão oficial de documentos do IFPI.

## 7. restrições

* O acesso deve ser restrito por perfil de usuário (professor, coordenação, direção, aluno, responsável).
* Os dados das ocorrências são sensíveis e protegidos; cada usuário só pode visualizar as informações pertinentes ao seu nível de acesso.

### 7.1  Restrições de Design

* O módulo deve ser desenvolvido utilizando a stack tecnológica padrão do SUAP (prioritariamente **Python/Django**).
* A integração deve usar as APIs e o banco de dados existentes do SUAP (autenticação, dados de alunos, etc.).
* O desenvolvimento deve seguir as normas de segurança e T.I. estabelecidas pela reitoria do IFPI.

---

### 7.2 Restrições de segurança

### 7.3  Restrições de Metodologia(Processos e Ferramentas)

## 8 Fluxo do Processo

O fluxo básico de uma ocorrência será:

1.  O **Professor** presencia um ato de indisciplina, acessa o SUAP, localiza o aluno e preenche o formulário de "Registrar Ocorrência".
2.  O sistema salva o registro e **notifica automaticamente** a **Coordenação** e o **Responsável** pelo aluno.
3.  A **Coordenação** acessa seu painel, analisa a nova ocorrência, define a medida pedagógica/disciplinar e atualiza o status (ex: "Medida aplicada").
4.  O **Responsável** acessa o SUAP, lê os detalhes da ocorrência e marca a opção "Confirmar Ciência".
5.  A **Coordenação** ou **Direção** pode, a qualquer momento, gerar o relatório PDF consolidado para arquivamento, impressão ou assinatura.
6.  O **Aluno** pode consultar seu próprio histórico de ocorrências e o status de cada uma.