# Documento de Visão: Módulo de Indisciplina IFPI

## 1. Escopo do Projeto

O Sistema Integrado de Gestão Disciplinar é uma implementação futura no suap (Sistema Unificado de Administração Pública) concebido para centralizar e automatizar o processo de registro, documentação, notificação e andamento de infrações disciplinares no IFPI. O sistema visa delimitar as características do projeto, garantindo que os setores da Instituição, a coordenação e os pais tenham acesso, cada um com um nível de acesso limitado, exceto pela coordenação, que teria total acesso. O objetivo principal é trazer uma gestão mais fluida ao trabalho da coordenação A solução visa facilitar o trabalho dos servidores (professores, coordenação, direção) e aumentar a transparência para alunos e seus responsáveis.

---

## 2. Problema

Existe uma demora considerável para que pais ou responsáveis tomem conhecimento das infrações cometidas pelos alunos. A coordenação acaba não dando conta, pois precisa registrar cada ocorrência no SUAP e ainda lidar com a montagem e o controle de uma extensa papelada, que segue em movimento de setor em setor

### 2.1 Instrução do Problema

| Tópico | Descrição |
| :--- | :--- |
| **O problema é** | O registro de indisciplina atual não é organizado, funcionando de forma lenta e burocrática. |
| **O que afeta** | Professores, coordenação, direção, alunos e pais. |
| **O impacto do problema é** | Falta de controle efetivo, perda de informações importantes e dificuldade dos pais em acompanhar o que aconteceu. |
| **Uma solução seria** | Um sistema integrado ao SUAP que registre as ocorrências de forma simples, centralize o histórico e gere relatórios prontos para assinatura. |

<br>

### 2.2 Problemas a serem resolvidos

| Problema | Descrição |
| :--- | :--- |
| **Falta de centralização** | Atualmente, cada professor ou setor registra as ocorrências de um jeito diferente (papel, planilhas, etc.), dificultando a consolidação. |
| **Comunicação ruim** | Pais e alunos não possuem um canal oficial e direto para acompanhar as ocorrências e as medidas aplicadas. |
| **Processo lento** | A formalização dos casos, a comunicação com os pais e a aplicação de medidas demoram para serem concluídas. |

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