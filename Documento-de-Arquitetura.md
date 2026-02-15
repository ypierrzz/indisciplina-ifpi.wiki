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

