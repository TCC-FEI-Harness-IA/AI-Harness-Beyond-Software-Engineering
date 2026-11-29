# IV. Arquitetura e Decisões de Projeto do *Harness*

A operacionalização do *Ralph Wiggum Loop* adaptado descrito na Seção~III requer decisões arquiteturais específicas para sustentar a execução *stateless* por etapa, impor contratos de comunicação entre o orquestrador e o modelo de linguagem, manter coerência de estado entre janelas isoladas e delimitar o consumo de recursos. Conceitualmente, a plataforma organiza-se em três camadas desacopladas: (i) um núcleo de domínio que concentra as regras de transição de fases, os critérios invariantes e o gerenciamento de estado; (ii) uma camada de coordenação responsável por conduzir o ciclo de inferência e garantir o isolamento de contexto; e (iii) uma camada externa de integração com provedores de inferência, persistência e observabilidade experimental. A [FIGURA 3: Arquitetura conceitual do harness, destacando a separação em camadas, o ciclo de estados do registro de resultados aprovados sincronizado à memória de aprendizados pontuais e a cadeia de validação e contenção] sintetiza esses componentes.

[FIGURA 3: Arquitetura conceitual do harness — componentes de orquestração, ciclo de estados do registro de resultados aprovados e memória de aprendizados pontuais, validação estrutural e mecanismos de contenção]

---

## A. Isolamento de Contexto e Padronização Instrucional

O princípio de reinicialização de contexto (*Fresh Context*) é garantido de forma determinística pelo orquestrador: toda transição entre subetapas (A.1 a C.3), toda troca de tarefa e toda retentativa após reprovação local instanciam uma nova janela de conversação vazia. O histórico bruto das interações anteriores é descartado da janela ativa, permanecendo acessível apenas na trilha de auditoria experimental. A única exceção controlada ocorre durante o ciclo de recuperação de saída estruturalmente malformada dentro de uma mesma invocação de etapa: nesse caso pontual, mantém-se temporariamente a janela corrente para que o modelo receba a instrução corretiva diretamente sobre a resposta recusada, sem reenviar integralmente o protocolo inicial nem consumir uma tentativa analítica da tarefa.

Todas as instruções internas das dez subetapas do *harness*, bem como os diagnósticos de recusa estrutural e os delimitadores de seção de entrada, foram padronizados em **inglês**. Essa decisão apoia-se em evidências da literatura de raciocínio multilíngue indicando maior estabilidade de seguimento de instruções e consistência inferencial em inglês mesmo quando o enunciado de entrada está em outro idioma~\cite{shi2023multilingualcot, liu2025contentformat}. A fidelidade ao idioma do usuário na resposta final é garantida explicitamente pelo critério de idioma definido em A.1 e verificado na síntese C.3. Como contrapartida arquitetural relevante, o detalhamento necessário para especificar rubricas, políticas de evidência e checagens de fidelidade produziu instruções extensas — variando de aproximadamente $670$ palavras nas etapas de extração e critérios gerais até cerca de $2.300$ palavras na resolução (B.1) e $3.050$ palavras na verificação local (B.2). Como essas instruções são reenviadas em cada nova janela isolada, sua extensão estabelece um piso estrutural de consumo de *tokens* de entrada, cujo impacto é quantificado na Seção~VI.

---

## B. Contrato Estruturado de Saída e Cadeia de Validação

Para que o orquestrador controle transições, dependências, revisões e aprovações de modo determinístico — sem depender de heurísticas frágeis sobre texto livre —, todas as etapas comunicam-se com o modelo por meio de um contrato de saída estruturado (em formato JSON). A validação dessas saídas opera em três níveis progressivos, concebidos para equilibrar resiliência operacional e rigor analítico:

1. **Extração e reparo sintático conservador:** o componente de interpretação extrai o objeto estruturado mesmo quando acompanhado de texto auxiliar ou blocos formatados e aplica reparos estritamente conservadores de delimitadores de fechamento ausentes apenas quando o provedor não sinaliza truncamento por limite de geração. Por princípio de integridade, o mecanismo jamais fabrica campos ausentes, completa cadeias interrompidas, converte tipos silenciosamente nem altera decisões de aprovação ou reprovação.
2. **Validação de contrato e integridade referencial:** uma vez obtida uma estrutura legível, verifica-se a conformidade ao esquema da etapa, a unicidade de identificadores de tarefas e critérios, a proteção contra sobrescrita dos critérios invariantes de validade técnica e revisão, a aciclicidade e validade das dependências lógicas entre tarefas, a cobertura exata de todos os critérios efetivos no relatório de verificação local e a consistência lógica entre o veredito final e a lista de critérios não atendidos.
3. **Recuperação diferenciada por classe de defeito:** saídas recusadas são classificadas em três categorias — **erro sintático** (ausência de estrutura válida), **violação de contrato** (estrutura legível que infringe regras de esquema, referência ou coerência) e **truncamento** (interrupção por limite de geração) —, acionando até **duas chamadas corretivas** na mesma janela de contexto com temperatura elevada ($1{,}0$) e orientação específica para cada defeito. A instrumentação registra separadamente o sucesso de transporte da chamada e a aceitação efetiva de conteúdo, distinguindo saídas válidas de origem, saídas reparadas sintaticamente e saídas recuperadas após retentativa.

---

## C. Gerenciamento de Estado entre Janelas Isoladas

A substituição do histórico contínuo por janelas reinicializadas transfere a responsabilidade pela continuidade semântica a dois repositórios explícitos de estado, mantidos fora da janela do modelo e injetados seletivamente em cada etapa:

- **Registro de resultados aprovados:** mantém a máquina de estados auditável das conclusões aprovadas, com três estados possíveis — **vigente**, **substituído** e **aguardando revalidação**. As transições ocorrem exclusivamente de maneira determinística e atômica na etapa B.3, após aprovação plena em B.2. Resultados substituídos permanecem registrados no histórico de revisões para evitar ciclos recorrentes de questionamento, mas deixam de compor as visões entregues às etapas finais (C.1 a C.3); tarefas que dependiam logicamente de um resultado substituído são suspensas transitivamente até revalidação.
- **Memória de aprendizados pontuais:** armazena fatos literais do enunciado (provenientes de A.4) e descobertas parciais aprovadas (provenientes de B.4), associando cada registro às suas fontes de origem. Realiza deduplicação exata com normalização restrita a espaços em branco — preservando a distinção entre maiúsculas e minúsculas indispensável a símbolos químicos, físicos e matemáticos — e projeta às etapas B e C exclusivamente aprendizados pontuais cujas fontes permaneçam vigentes. Quando uma revisão altera o registro de resultados aprovados, os aprendizados derivados de tarefas substituídas são retirados automaticamente (ou restaurados em caso de confirmação), enquanto as notas oriundas do enunciado original são preservadas de forma incondicional.

---

## D. Mecanismos de Contenção (*Guardrails*), Política de Temperatura e Encerramento *Fail-Closed*

Em arquiteturas iterativas baseadas em modelos probabilísticos, a ausência de limites explícitos expõe a execução a laços infinitos de reprovação e a explosão de custos. Para controlar esses riscos, o *harness* incorpora um conjunto de sete limites operacionais rígidos combinados a uma política estritamente ***fail-closed***: ao atingir qualquer teto de tentativas, tarefas, chamadas, *tokens* ou tempo — ou ao esgotar as tentativas de recuperação de formato —, a sessão é encerrada imediatamente como falha explícita, sem promover candidatos reprovados nem improvisar respostas de contorno. A política *fail-closed* privilegia a garantia de que toda resposta entregue cumpriu o protocolo integral de verificação, assumindo deliberadamente o custo de converter impasses arquiteturais em falhas mensuráveis.

A [TABELA I: Mecanismos de contenção operacional, limites de orçamento e política dinâmica de temperatura do harness] consolida os limites operacionais adotados e a política dinâmica de temperatura projetada para evitar repetições determinísticas quando a sessão opera sob temperatura base nula ($0{,}0$).

[TABELA I: Mecanismos de contenção operacional, limites de orçamento e política dinâmica de temperatura do harness]

| Dimensão | Mecanismo / Condição Operacional | Limite ou Política Adotada |
|---|---|---|
| **Contenção de ciclos** | Planos candidatos em Planejamento (A.2 $\rightleftarrows$ A.3) | Máximo de **5** planos candidatos por sessão. |
| **Contenção de ciclos** | Tentativas por tarefa na Execução (B.1 $\rightleftarrows$ B.2) | Máximo de **5** tentativas de resolução por tarefa. |
| **Contenção de ciclos** | Rodadas de planejamento adicional (C.2) | Máximo de **2** rodadas complementares por sessão. |
| **Contenção de escopo** | Tarefas acumuladas na sessão | Teto de **12** tarefas (incluindo tarefas adicionais e revisoras). |
| **Contenção de recursos** | Invocações totais ao modelo de linguagem | Teto de **60** chamadas por sessão. |
| **Contenção de recursos** | Reserva de orçamento para síntese final (C.3) | Reserva mínima de **4.000** *tokens* dentro do teto global da sessão. |
| **Contenção temporal** | Tempo máximo por sessão | Limite nominal de **600 s**, verificado nas transições entre chamadas. |
| **Recuperação estrutural** | Retentativas por saída malformada ou fora de contrato | Até **2** chamadas corretivas na mesma janela por invocação recusada. |
| **Política de temperatura** | Etapas regulares e todos os verificadores (A.1, A.3, A.4, B.1 inicial, B.2, B.4, C.1–C.3) | Temperatura base da sessão ($0{,}0$ nos experimentos). |
| **Política de temperatura** | Revisão semântica de plano em A.2 após reprovação de A.3 | Escalonamento progressivo: candidato 2 a **$0{,}5$**; candidatos 3 a 5 a **$1{,}0$**. |
| **Política de temperatura** | Retentativa de tarefa em B.1 após reprovação de B.2 e recuperação de formato | Temperatura elevada (**$1{,}0$**), retornando à temperatura base na etapa seguinte. |
| **Política de encerramento** | Atingimento de qualquer limite ou esgotamento de recuperação | ***Fail-closed***: encerramento explícito sem entrega de resposta final. |

Na análise arquitetural da implementação avaliada, identificou-se uma vulnerabilidade relevante no mecanismo de contenção: o limite de saída enviado em cada invocação individual ao modelo corresponde a todo o saldo remanescente do orçamento global da sessão (sem teto restritivo por chamada), enquanto o limite temporal de $600\text{ s}$ é checado apenas nas fronteiras entre chamadas (controle não preemptivo). Conforme evidenciado na Seção~VII, essa combinação permitiu que laços degenerados de geração em chamadas isoladas extrapolassem amplamente o teto temporal antes que a sessão pudesse ser encerrada.

---

## E. Instrumentação Experimental e Observabilidade

Para viabilizar a avaliação científica reproduzível e a análise de causa raiz, o *harness* foi integrado a um ambiente de experimentação que executa de forma pareada e independente a inferência direta e a inferência orquestrada sobre exatamente as mesmas questões e instruções. Cada execução registra integralmente a trilha de etapas, os planos candidatos aprovados e reprovados, as decisões de verificação, os aprendizados acumulados, as temperaturas efetivamente aplicadas, os diagnósticos de formato, o consumo de *tokens* (entrada e saída) e a latência individual por chamada. Além da execução automatizada em lote, uma interface visual de observabilidade permite inspecionar cada sessão tanto em linha cronológica quanto em representação de grafo do fluxo A.1–C.3, apoiando a auditoria qualitativa dos acertos, regressões e falhas operacionais discutidos nas seções seguintes.
