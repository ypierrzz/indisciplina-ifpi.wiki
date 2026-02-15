## 1. Introdução
Este documento descreve a estrutura técnica e as decisões de design para o Módulo de Indisciplina do IFPI. O objetivo é garantir que o sistema seja robusto, fácil de manter e totalmente integrado ao SUAP, seguindo os requisitos de padronização e rastreabilidade definidos no Documento de Visão.

## 2. Representação Arquitetural
A arquitetura do sistema é baseada no padrão **MVC (Model-View-Controller)**, aproveitando a infraestrutura já existente do SUAP (Django/Python). Essa escolha facilita a integração com os dados de alunos, servidores e turmas que já estão na base de dados institucional.

| Camada | Responsabilidade |
| --- | --- |
| **Interface (View)** | Telas em HTML/CSS (Bootstrap) integradas ao layout do SUAP para registro e consulta. |
| **Lógica (Controller)** | Processamento das regras de negócio, validação de reincidências e controle de fluxo entre setores. |
| **Dados (Model)** | Persistência das infrações, pareceres, assinaturas digitais e histórico disciplinar. |

