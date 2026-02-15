## 1. Escopo do Projeto
Este projeto propõe um módulo integrado ao SUAP para padronizar, registrar e acompanhar ocorrências disciplinares de alunos no IFPI. A coordenação concentra o controle do processo, enquanto professores, setores pedagógicos, diretorias e responsáveis legais acessam apenas as partes que lhes cabem. O sistema substitui a tramitação manual por um fluxo digital único, com histórico completo e comunicação formal.

## 2. Problema
O processo disciplinar no IFPI é despadronizado: cada setor registra e encaminha ocorrências de um jeito. Isso cria retrabalho, demora e sensação de injustiça, porque casos parecidos acabam recebendo tratamentos diferentes. Além disso, o histórico do aluno fica disperso, sem linha do tempo clara, e a coordenação perde tempo tentando juntar informações, documentos e assinaturas. Quando a comunicação com responsáveis chega tarde, a confiança no processo cai e aumentam os conflitos e contestações.

### 2.1 Instrução do Problema

| **O problema é** | **Descrevendo o problema** |
| --- | --- |
| Hoje o processo disciplinar não segue um padrão único. Cada setor registra, encaminha e decide de um jeito, e isso vira retrabalho e sensação de injustiça. | As ocorrências chegam e são tratadas de formas diferentes dependendo de quem recebe e de onde passam. Falta um roteiro institucional claro: uns documentam muito, outros quase nada; uns encaminham rápido, outros travam. No fim, a coordenação precisa “remendar” o processo, juntando informações soltas para tentar dar coerência ao caso. |
| **O que acontece** | **Descrever o que afeta, quem afeta** |
| O professor relata a situação de uma forma, a coordenação lança no SUAP com outro formato, e os setores seguintes pedem documentos ou passos diferentes. Cada ocorrência vira um improviso novo. | Isso pesa direto na coordenação e nos professores, que perdem tempo refazendo registro e correndo atrás de informação. Afeta também a equipe pedagógica e a direção, que recebem casos incompletos ou fora de ordem. Pais/responsáveis ficam confusos porque recebem versões diferentes do mesmo fato, e o aluno sente que o tratamento muda conforme o setor. |
| **O impacto do problema é** | **Que prejuízo causa** |
| A falta de padrão enfraquece o processo, atrasa decisões e abre margem para contestação. | A escola passa imagem de desorganização e injustiça. Medidas disciplinares ficam frágeis porque não há histórico claro e único. Isso desgasta a relação com a família, aumenta conflitos em reuniões e pode até anular providências por falta de registro correto e rastreável. |
| **Uma solução seria** | **Descreva a sua solução** |
| Implantar um módulo disciplinar padronizado, integrado ao SUAP, para organizar todo o fluxo. | Criar, dentro do SUAP, uma ferramenta de gestão disciplinar que unifique e formalize o tratamento de ocorrências. O ponto de partida é um formulário eletrônico padrão, preenchido por docentes ou servidores, assegurando a consistência dos relatos. O sistema orienta a classificação da ocorrência (leve, média ou grave) conforme as normas do IFPI. A ocorrência segue um fluxo digital com atribuições claras: coordenação analisa, pedagógico emite pareceres e a direção atua em casos graves. O sistema gera automaticamente documentos oficiais em PDF (advertências, termos de ciência) e mantém um histórico completo por aluno, com notificações automáticas aos responsáveis. |

### 2.2 Problemas a serem resolvidos

| Problema | Descrição |
| --- | --- |
| Despadronização do processo disciplinar | Cada setor registra e encaminha ocorrências de um jeito, gerando tratamentos desiguais para casos semelhantes. |
| Retrabalho e sobrecarga da coordenação | Ocorrências chegam incompletas, obrigando a coordenação a reescrever relatos e buscar documentos faltantes. |
| Tramitação lenta e sem controle | O fluxo não possui roteiro oficial nem prazos, resultando em casos parados e dificuldade de rastreamento. |
| Histórico disperso e frágil | Informações espalhadas dificultam decisões embasadas e enfraquecem a defesa da instituição em contestações. |

## 3. Descrição das Partes Interessadas e dos Usuários
O módulo de indisciplina envolve vários participantes. Cada um tem responsabilidades bem definidas dentro de um fluxo único, garantindo que toda ocorrência siga o mesmo caminho institucional.

### 3.1 Resumo das partes interessadas

| Nome | Descrição | Função |
| --- | --- | --- |
| Docentes / Servidores | Presenciam ou identificam a conduta inadequada no dia a dia. | Abrir ocorrências no padrão do sistema e anexar evidências. |
| Coordenação de Curso | Centro do processo disciplinar e gestora do fluxo. | Revisar registros, enquadrar no regimento e encaminhar para os setores responsáveis. |
| Setores Pedagógicos e Apoio | Atuam em orientações educativas e acompanhamento contínuo. | Emitir pareceres pedagógicos e registrar medidas educativas. |
| Diretorias (Ensino / Geral) | Instâncias de decisão para casos médios e graves. | Avaliar ocorrências encaminhadas e autorizar sanções conforme o regimento. |
| Pais / Responsáveis | Devem ser informados sobre o comportamento e as medidas aplicadas. | Receber notificações formais e acompanhar o histórico disciplinar do aluno. |

## 4. Visão Geral do Produto

### 4.1 Perspectiva do Produto
O módulo de indisciplina funcionará como uma extensão do SUAP, utilizando a base de dados de alunos e servidores já existente para eliminar a necessidade de cadastros duplicados e garantir a integridade das informações.

### 4.2 Resumo dos Recursos
*   **Registro Padronizado:** Formulário único para relatos de ocorrências.
*   **Fluxo de Trabalho (Workflow):** Tramitação digital automática entre setores.
*   **Gestão de Documentos:** Geração automática de PDFs e coleta de assinaturas digitais.
*   **Comunicação Automática:** Envio de alertas para responsáveis via canais oficiais.
*   **Histórico Consolidado:** Linha do tempo disciplinar por aluno.

## 5. Recursos do Produto (Funcionalidades)
1.  **Abertura de Ocorrência:** Interface simples para relato do fato com anexos.
2.  **Validação e Enquadramento:** Ferramenta para a coordenação classificar a infração.
3.  **Parecer Pedagógico:** Espaço para registro de intervenções educativas.
4.  **Assinatura Eletrônica:** Validação de termos e advertências sem necessidade de papel.
5.  **Painel de Acompanhamento:** Dashboard para visualizar casos pendentes e prazos.

## 6. Restrições
*   **Design:** Deve seguir a identidade visual e os padrões de usabilidade do SUAP.
*   **Segurança:** Acesso restrito por perfil (quem registra não necessariamente decide).
*   **Metodologia:** O desenvolvimento deve seguir os padrões de integração de módulos do IFPI.
