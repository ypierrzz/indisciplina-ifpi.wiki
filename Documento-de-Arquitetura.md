# Documento de Arquitetura: Módulo de Indisciplina IFPI

## 1. Introdução
Este documento descreve a estrutura técnica e as decisões de design para o Módulo de Indisciplina do IFPI. O objetivo é garantir que o sistema seja robusto, fácil de manter e totalmente integrado ao SUAP, seguindo os requisitos de padronização e rastreabilidade definidos no Documento de Visão.

## 2. Representação Arquitetural
A arquitetura do sistema é baseada no padrão **MVC (Model-View-Controller)**, aproveitando a infraestrutura já existente do SUAP (Django/Python). Essa escolha facilita a integração com os dados de alunos, servidores e turmas que já estão na base de dados institucional.

| Camada | Responsabilidade |
| --- | --- |
| **Interface** | Telas em HTML/CSS integradas ao layout do SUAP para registro e consulta. |
| **Lógica** | Processamento das regras de negócio, validação de reincidências e controle de fluxo entre setores. |
| **Dados** | Persistência das infrações, pareceres, assinaturas digitais e histórico disciplinar. |

## 3. Metas e Restrições de Arquitetura
Para que o sistema funcione bem no dia a dia do campus, precisamos respeitar alguns pontos técnicos:

*   **Integração Total:** O módulo deve "conversar" diretamente com as tabelas de Aluno e Servidor do SUAP.
*   **Segurança e Papéis:** O acesso é controlado por perfis. Um professor registra a ocorrência, mas apenas a coordenação pode validar e a direção decidir sobre casos graves.
*   **Rastreabilidade:** Cada alteração ou assinatura deve gerar um log (registro) de quem fez e quando fez, para evitar contestações legais.
*   **Disponibilidade:** O sistema deve estar disponível sempre que o SUAP estiver, sem lentidão no registro de fotos ou anexos.

## 4. Visão de Dados (Entidades Principais)
Abaixo estão as principais informações que o sistema vai gerenciar, organizadas para garantir que nada se perca no processo.

| Entidade | Atributos Principais | Descrição |
| --- | --- | --- |
| **Aluno** | ID, Nome, Matrícula, Email, Turma | Dados vindos do SUAP. |
| **Responsável** | ID, Nome, Email, Telefone, Relação | Contatos para envio de notificações automáticas. |
| **Infração** | ID, Descrição, Data/Hora, Local, Status | O registro bruto do fato ocorrido. |
| **Penalidade** | ID, Tipo (Leve, Média, Grave), Prazo, Descrição | Definida pela coordenação conforme o regimento. |
| **Notificação** | ID, Mensagem, Data de Envio, Status de Leitura | Controle da comunicação com os pais. |
| **Assinatura** | ID, Usuário, Hash Digital, Data/Hora | Validação eletrônica das autoridades escolares. |

## 5. Mecanismos de Design
O fluxo disciplinar será controlado por um motor de **Workflow (Fluxo de Trabalho)**. Isso garante que uma ocorrência não "pule" etapas:

1.  **Registro:** Professor preenche o formulário padrão.
2.  **Triagem:** Coordenação recebe alerta, analisa reincidência e classifica o tipo.
3.  **Encaminhamento:** O sistema abre acesso para o Pedagógico ou Direção conforme a gravidade.
4.  **Ciência:** Notificação automática para o aluno e responsáveis.
5.  **Finalização:** Coleta de assinaturas digitais e arquivamento no prontuário do aluno.

## 6. Infraestrutura Tecnológica
*   **Linguagem:** Python (Django Framework).
*   **Banco de Dados:** PostgreSQL (base unificada do SUAP).
*   **Comunicação:** Servidor de e-mail e API de mensagens para notificações.
*   **Documentação:** Geração de relatórios e termos em PDF usando bibliotecas padrão de mercado.

## 7. Considerações Finais
Esta arquitetura foi pensada para eliminar o "improviso" no tratamento das infrações. Ao centralizar os dados e automatizar o fluxo, o IFPI ganha segurança jurídica e transparência, permitindo que a coordenação foque no aspecto educativo e não apenas na burocracia de juntar papéis.
