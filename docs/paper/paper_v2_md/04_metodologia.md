# III. Metodologia: Adaptação do *Ralph Wiggum Loop*

A adaptação do *Ralph Wiggum Loop*~\cite{ghuntley2025ralph} para a resolução generalista de perguntas em linguagem natural preserva os dois princípios estruturais da formulação original — a decomposição em unidades pequenas executadas em janelas de contexto reinicializadas (*Fresh Context*) e a verificação iterativa orientada a critérios de aceite —, mas exige redefinições conceituais profundas. Na engenharia de software, o produto constrói-se incrementalmente em um repositório versionado e cada história de usuário dispõe de compilador e testes automatizados determinísticos como oráculo objetivo de validação. Em perguntas abertas ou de múltipla escolha em linguagem natural, não há código a entregar nem suíte de testes executáveis: as tarefas convertem-se em etapas de raciocínio, a verificação local e global passa a depender de critérios semânticos e técnicos avaliados pelo próprio modelo, e torna-se indispensável uma fase final dedicada a consolidar os resultados aprovados em uma resposta coesa e fiel ao enunciado.

A [FIGURA 2: Fluxo conceitual do Ralph Wiggum Loop adaptado em três macrofases (Planejamento, Execução em Loop e Criação da Resposta Final), destacando a reinicialização de contexto entre etapas, os repositórios explícitos de resultados e aprendizados e os limites de execução sob política fail-closed] apresenta a visão geral da arquitetura proposta. O fluxo organiza-se em três macrofases — **A. Planejamento**, **B. Execução em Loop** e **C. Criação da Resposta Final** — articuladas em torno de dois repositórios explícitos de estado que medeiam a comunicação entre janelas isoladas: o **livro de resultados**, responsável por manter o ciclo de vida auditável das conclusões aprovadas, e a **memória transversal de aprendizados**, responsável por propagar fatos parciais e dados literais do enunciado com rastreabilidade de origem.

[FIGURA 2: Fluxo conceitual do Ralph Wiggum Loop adaptado — alinhado à Figura 1 do artigo resumido e ao diagrama atualizado em `docs/paper/diagrams/ralph_loop_desenho.excalidraw`]

Para ilustrar concretamente o comportamento conceitual de cada etapa ao longo desta seção, adota-se o seguinte enunciado de referência:

> **Exemplo de referência (Entrada do usuário):**
> *Qual dos seguintes números é simultaneamente primo, par e maior que 2?*
> A) 2  B) 4  C) 6  D) Nenhuma das anteriores

As expressões apresentadas nas subseções seguintes formalizam o fluxo lógico de informação de cada subetapa. *Pergunta do usuário* designa o enunciado original; *Instrução X* representa o conjunto fixo de diretrizes conceituais da etapa correspondente; e elementos entre colchetes $[ \dots ]$ indicam entradas condicionais presentes apenas em cenários específicos, como revisões de plano, retentativas após reprovação ou auditoria corretiva de resultados prévios.

---

## A. Planejamento (Etapas A.1 a A.4)

A macrofase de Planejamento transforma a solicitação original em um plano de raciocínio verificado antes que qualquer tarefa ingresse na execução. Ela compõe-se de **quatro subetapas sequenciais**, incorporando um ciclo interno de auditoria semântica entre a proposição do plano (A.2) e sua validação (A.3), seguido pelo registro inicial dos dados literais do enunciado (A.4).

### 1. Definição dos critérios de aceite gerais (A.1)

Como a conclusão isolada de subtarefas não entrega automaticamente uma resposta acabada ao usuário, a etapa A.1 estabelece o contrato global que a resposta final deverá satisfazer: o conteúdo obrigatório a determinar, o idioma esperado (preservando o idioma do enunciado original, salvo orientação explícita em contrário), o formato de apresentação e as restrições reais declaradas no pedido. Por princípio de fidelidade, diretrizes genéricas de clareza não autorizam inventar limites artificiais de extensão nem converter justificativas opcionais em exigências obrigatórias. O fluxo lógico é dado por:

$$\text{\textit{Pergunta do usuário}} + \text{\textit{Instrução A.1}} \longrightarrow \text{\textit{Critérios de Aceite Gerais (A.1)}}$$

Os critérios resultantes permanecem registrados no estado global da sessão para orientar a auditoria de cobertura do plano em A.3, a avaliação global de suficiência em C.1 e a redação final em C.3.

> **Exemplo (A.1):** Para o enunciado de referência, A.1 estabelece que a resposta final deve: (i) ser redigida em Português do Brasil; (ii) determinar inequivocamente qual alternativa atende simultaneamente às condições de ser primo, par e maior que 2; e (iii) apresentar correspondência exata com uma das alternativas oferecidas (A a D), respeitando o formato solicitado.

### 2. Geração do plano candidato (A.2)

A etapa A.2 decompõe a pergunta em uma sequência ordenada de tarefas de objetivo único. Cada tarefa possui identificação própria, descrição autossuficiente, um conjunto de critérios individuais de aceite e, quando necessário, dependências lógicas explícitas em relação a tarefas anteriores. Conceitualmente, a saída de A.2 constitui um **plano candidato** que ainda não entra na fila de execução: sua aprovação depende da auditoria independente da etapa A.3.

A formulação do plano obedece a cinco princípios de projeto destinados a prevenir ambiguidades e vieses precoces: (i) evitar especificações redundantes de entradas e saídas que compitam com os critérios de aceite; (ii) assegurar que os critérios de uma mesma tarefa sejam **complementares entre si**, nunca mutuamente exclusivos; (iii) exigir que toda tarefa apresente resultado acompanhado de **explicação fundamentada** (fórmulas, substituições com unidades, convenções ou justificativa lógica), tornando o raciocínio auditável na verificação local; (iv) preservar **neutralidade epistêmica**, mantendo conclusões, valores, classificações e ordenações em aberto no enunciado das tarefas e dos critérios, sem antecipar respostas; e (v) permitir dependências lógicas explícitas entre tarefas, mediadas pela memória de aprendizados, sem violar o princípio do objetivo único.

Quando um plano candidato é reprovado em A.3, a etapa A.2 é reexecutada em uma **nova janela de contexto**, recebendo exclusivamente a pergunta original, o último plano reprovado e o diagnóstico da reprovação:

$$\text{\textit{Pergunta do usuário}} + [\text{\textit{Último Plano Reprovado}} + \text{\textit{Diagnóstico A.3}}] + \text{\textit{Instrução A.2}} \longrightarrow \text{\textit{Plano Candidato (A.2)}}$$

Para evitar ciclos repetitivos quando a sessão opera sob geração determinística (temperatura base nula), a revisão de planos adota **escalonamento progressivo de temperatura**: o primeiro candidato usa a temperatura base da sessão; o segundo eleva-a a um patamar intermediário ($0{,}5$); e os candidatos subsequentes, do terceiro ao quinto, operam em regime exploratório mais amplo ($1{,}0$).

> **Exemplo (A.2):** Para o enunciado de referência, um plano candidato adequado define quatro tarefas: T1 (identificar, com justificativa, quais valores dentre 2, 4 e 6 são primos), T2 (identificar quais são pares), T3 (identificar quais são estritamente maiores que 2) e T4 (dependente de T1, T2 e T3, determinar a interseção dos três conjuntos e mapear o resultado às alternativas A–D, com explicação). Cada tarefa combina critérios complementares que exigem justificativa e delimitam estritamente o seu escopo analítico.

### 3. Validação semântica da decomposição (A.3)

A validação puramente estrutural de um plano é insuficiente para garantir qualidade analítica: um plano formalmente bem constituído pode omitir restrições essenciais do enunciado ou embutir conclusões antecipadas nos próprios critérios, induzindo a etapa de execução a validar respostas conformes a uma especificação defeituosa. Para mitigar esse risco, a etapa A.3 atua como um auditor semântico independente, executado em janela limpa e na temperatura base da sessão, confrontando o plano candidato com a pergunta original (referência soberana) e com os critérios gerais de A.1:

$$\text{\textit{Pergunta do usuário}} + \text{\textit{Critérios Gerais (A.1)}} + \text{\textit{Plano Candidato (A.2)}} + \text{\textit{Instrução A.3}} \longrightarrow \text{\textit{Veredito A.3 (Aprovado / Reprovado)}}$$

A auditoria avalia o plano segundo uma **rubrica fixa de sete princípios**:
1. **Fidelidade:** preservação integral de referentes, unidades, relações temporais, condições simultâneas e restrições do enunciado, sem omissão de premissas nem troca de grandezas;
2. **Neutralidade:** ausência de resultados, classificações, comparações ou prioridades antecipadas que não constem no pedido original;
3. **Aplicabilidade:** previsão explícita de verificação ou justificativa para toda fórmula ou método planejado;
4. **Qualidade dos critérios:** verificabilidade objetiva, complementaridade interna e exigência de resultado fundamentado;
5. **Coerência:** delimitação clara de escopo, ordem executável e validade das dependências lógicas declaradas;
6. **Cobertura:** suficiência do conjunto de tarefas — incluindo sua integração — para alcançar a determinação pedida, reservando à síntese final apenas a redação e a conferência literal;
7. **Necessidade:** eliminação de tarefas burocráticas, redundantes ou dedicadas apenas a copiar dados ou formatar marcadores finais.

Em caso de reprovação, A.3 emite um diagnóstico estruturado identificando a tarefa, o critério afetado, o defeito bloqueante e o ajuste investigativo necessário, devolvendo o fluxo a A.2 até o limite de **cinco planos candidatos**. Caso o limite se esgote sem aprovação, a sessão encerra-se sob **política de encerramento seguro (*fail-closed*)**, recusando-se a executar um plano inválido. Somente após aprovação em A.3 o plano é confirmado uma única vez na fila de execução.

### 4. Extração de aprendizados iniciais do enunciado (A.4)

Confirmado o plano, a etapa A.4 executa em janela isolada recebendo **exclusivamente a pergunta original**, sem acesso aos critérios de A.1 nem às tarefas de A.2:

$$\text{\textit{Pergunta do usuário}} + \text{\textit{Instrução A.4}} \longrightarrow \text{\textit{Aprendizados Iniciais do Enunciado}}$$

Sua função é registrar dados literais e atômicos presentes no enunciado — valores numéricos acompanhados de unidades, alternativas literais com suas letras, fórmulas fornecidas, tabelas, definições e condições simultâneas — sem efetuar cálculos, conversões ou deduções. Esses registros pré-populam a **memória transversal de aprendizados** com marcação explícita de origem vinculada ao enunciado antes do início da primeira tarefa. Esse mecanismo protege a integridade factual sob o regime de *Fresh Context*, evitando que a omissão de um detalhe na descrição de uma subtarefa provoque perda de informação. Quando o enunciado não contém dados específicos a destacar, a lista vazia constitui saída válida.

> **Exemplo (A.4):** Para o enunciado de referência, A.4 registra na memória transversal:
> - *(Origem: Enunciado)* Alternativas: A) 2; B) 4; C) 6; D) Nenhuma das anteriores.
> - *(Origem: Enunciado)* Condições exigidas simultaneamente: ser primo, ser par e ser maior que 2.

---

## B. Execução em Loop (Etapas B.1 a B.4)

A macrofase de Execução em Loop processa sequencialmente a fila de tarefas confirmadas aplicando **isolamento rigoroso de contexto (*Fresh Context*) a cada invocação de etapa**: não apenas na transição entre tarefas distintas, mas também entre resolução e verificação (B.1 $\rightarrow$ B.2), entre uma reprovação e a tentativa seguinte (B.2 $\rightarrow$ B.1), na extração de aprendizados (B.4) e em toda a macrofase final (C.1 a C.3). A única exceção controlada ocorre em chamadas de recuperação de formato malformado dentro da própria invocação de etapa, detalhada na Seção~IV. Dessa forma, o histórico bruto de tentativas descartadas não se acumula na janela de contexto, buscando conter o *context rot*~\cite{hong2025context}; toda transferência de conhecimento entre etapas ocorre de maneira explícita pela memória transversal de aprendizados, mantida separada dos resultados consolidados.

### 1. Seleção e resolução da tarefa (B.1)

A cada ciclo, a próxima tarefa pendente na fila é selecionada e iniciada em uma **janela de contexto vazia**. A etapa B.1 recebe apenas a descrição da tarefa, o seu **conjunto efetivo de critérios** (os critérios definidos no planejamento acrescidos dos critérios invariantes do *harness*), a memória transversal de aprendizados com indicação de origem de cada fato, eventuais resultados prévios explicitamente submetidos à revisão (quando a tarefa origina-se de C.2) e, a partir da segunda tentativa, o registro estruturado das tentativas reprovadas anteriores e dos respectivos motivos de rejeição:

$$\text{\textit{Aprendizados}} + \text{\textit{Tarefa (Critérios Efetivos)}} + [\text{\textit{Resultados em Revisão}}] + [\text{\textit{Tentativas Anteriores}}] + \text{\textit{Instrução B.1}} \longrightarrow \text{\textit{Resolução Preliminar}}$$

Conceitualmente, a resolução separa o **desenvolvimento analítico detalhado** da **conclusão autossuficiente**, além de emitir vereditos individuais fundamentados (**confirmado** ou **substituído**) quando se trata de uma tarefa revisora. A etapa opera sob uma política unificada de evidência e consistência — compartilhada com B.2 e C.1 — que admite tanto resultados exatos quanto aproximações ou escolhas por melhor ajuste devidamente justificadas, mas proíbe igualdades falsas entre um valor calculado e uma alternativa aproximada, exigindo conferência da base analítica antes de qualquer aproximação. Em retentativas após reprovação de B.2, B.1 inicia em janela nova com temperatura elevada ($1{,}0$), orientada a enfrentar diretamente a objeção apontada preservando conclusões já válidas que não foram refutadas.

> **Exemplo (B.1 — Tarefa T1):** Em janela limpa contendo apenas os dois aprendizados iniciais do enunciado, B.1 resolve T1 verificando os divisores de 2, 4 e 6 e produz a conclusão autossuficiente: *"Entre as alternativas numéricas (2, 4, 6), apenas o número 2 é primo, pois admite exatamente dois divisores positivos distintos (1 e 2), enquanto 4 (divisível por 2) e 6 (divisíveis por 2 e 3) são compostos."*

### 2. Verificação local de critérios e validade técnica (B.2)

A etapa B.2 executa em uma nova janela de contexto, retornando à temperatura base da sessão, para auditar a resolução preliminar frente ao **conjunto efetivo de critérios** da tarefa. Além dos critérios formulados durante o planejamento, o *harness* impõe deterministicamente dois critérios invariantes que o planejador não pode omitir nem sobrescrever:

- **Critério obrigatório de validade técnica (em toda tarefa):** exige que a resolução seja tecnicamente defensável para o objetivo proposto — premissas fornecidas ou justificadas sem tratar hipóteses como fatos, preservação de referentes, unidades e condições, aplicabilidade do método adotado, verificação efetiva da relação decisiva (além da mera aparência de explicação), coerência entre cálculo, texto e conclusão, e simetria de evidência ao comparar candidatos;
- **Critério obrigatório de verificação de revisão (em tarefas revisoras criadas por C.2):** exige que cada resultado sob auditoria receba exatamente um veredito (**confirmado** ou **substituído**) efetivamente demonstrado pela investigação, vedando substituições motivadas apenas por recência ou reformulação estilística.

Para garantir enquadramento preciso do escopo, B.2 recebe a identificação e a descrição da tarefa, a resolução preliminar, os critérios efetivos, eventual proposta de revisão e a memória de aprendizados (utilizada estritamente para conferência factual de dados, nunca como critério de aceite adicional):

$$\text{\textit{Tarefa}} + \text{\textit{Resolução Preliminar}} + \text{\textit{Critérios Efetivos}} + [\text{\textit{Proposta de Revisão}}] + \text{\textit{Aprendizados (Ref.)}} + \text{\textit{Instrução B.2}} \longrightarrow \text{\textit{Decisão (Aprovado / Reprovado)}}$$

A aprovação exige o atendimento simultâneo de **todos** os critérios efetivos; assim, uma resposta que atenda formalmente aos critérios planejados pode ser reprovada exclusivamente por falha técnica. Os critérios invariantes de validade técnica e de revisão são avaliados de maneira independente. Diante de qualquer critério não atendido, B.2 aponta a falha concreta e indica o ponto a ser investigado sem fornecer a resposta corrigida, devolvendo a tarefa para nova tentativa em B.1 (em janela limpa e com temperatura $1{,}0$). O ciclo admite até **cinco tentativas por tarefa**; a quinta reprovação encerra imediatamente a sessão sob política *fail-closed*, sem promover soluções rejeitadas.

> **Exemplo (B.2 — Tarefa T2, cenário de reprovação e recuperação):** Suponha que, na primeira tentativa de T2 (*identificar números pares*), o modelo extrapole o escopo e antecipe a resposta final afirmando que *"como apenas 2 é primo e não é maior que 2, a resposta é D"*. Em janela isolada, B.2 reconhece a validade da verificação de paridade, mas reprova a tentativa por violação de escopo. O *harness* abre então uma nova janela para a segunda tentativa de B.1, fornece o resumo da tentativa rejeitada com o diagnóstico de B.2 e eleva a temperatura para $1{,}0$. O modelo refaz T2 restrito à divisibilidade por 2 (concluindo que 2, 4 e 6 são pares), e uma nova chamada isolada de B.2 (na temperatura base) aprova todos os critérios, incluindo a validade técnica.

### 3. Persistência no livro de resultados e sincronização de estado (B.3)

Aprovada a tarefa em B.2, a etapa B.3 consolida deterministicamente o resultado aprovado — sem nova chamada ao modelo de linguagem — no **livro de resultados**, descartando do conjunto ativo todas as tentativas reprovadas:

$$\text{\textit{Resolução Aprovada}} + [\text{\textit{Vereditos de Revisão Aprovados}}] \longrightarrow \text{\textit{Livro de Resultados}} + \text{\textit{Sincronização da Memória de Aprendizados}}$$

Em vez de atuar como um repositório meramente cumulativo, o livro de resultados administra um ciclo de vida auditável em três estados para cada tarefa: **vigente** (ativo para verificação global e síntese final), **substituído** (retirado do conjunto ativo após revisão, mas preservado no histórico para rastreabilidade) e **aguardando revalidação** (suspenso temporariamente por depender de uma conclusão substituída). Quando a tarefa recém-aprovada é revisora, seus vereditos são aplicados **atomicamente**: resultados marcados como substituídos deixam o estado vigente e todos os seus dependentes lógicos transitivos passam a aguardar revalidação; resultados confirmados permanecem ou retornam ao estado vigente, com registro de confirmação para evitar reabertura cíclica de conflitos já resolvidos. De forma sincronizada, a memória transversal de aprendizados retira fatos cujas fontes deixaram de ser vigentes — ou os restaura em caso de confirmação — preservando incondicionalmente os dados literais extraídos do enunciado em A.4.

### 4. Extração de aprendizados pontuais (B.4)

Logo após B.3, a etapa B.4 executa em **janela própria e isolada** — sem herdar a transcrição bruta de B.1 — recebendo a descrição da tarefa, o resultado aprovado, o histórico estruturado das tentativas e vereditos e os aprendizados já registrados (para evitar repetições):

$$\text{\textit{Tarefa}} + \text{\textit{Resultado Aprovado}} + \text{\textit{Histórico da Tarefa}} + \text{\textit{Aprendizados Existentes}} + \text{\textit{Instrução B.4}} \longrightarrow \text{\textit{Novos Aprendizados Pontuais}}$$

Cada aprendizado deve destilar um resultado parcial novo da tarefa aprovada em uma proposição concisa composta por dois elementos: o **fato compacto** (nomeando explicitamente objeto, grandeza, valor, unidade, sinal, condições ou caráter aproximado) e uma **breve justificativa** que o sustenta. Valores refutados em tentativas rejeitadas, instruções operacionais, critérios de aceite e relatos procedimentais são vedados. Quando uma tarefa restabelece de forma independente um fato já presente na memória, a nova fonte de procedência é associada ao registro existente; repetições textuais exatas (normalizadas apenas por espaçamento, preservando distinção entre maiúsculas e minúsculas para símbolos científicos) são eliminadas deterministicamente.

> **Exemplo (B.4 — Tarefas T1 a T4):** Após a aprovação de T1, B.4 registra um único fato novo autossuficiente: *(Origem: T1) Entre 2, 4 e 6, somente o número 2 é primo, pois 4 e 6 possuem divisores próprios além de 1 e si mesmos.* Ao término de T2, T3 e T4, cada ciclo incorpora apenas sua contribuição específica (todos os valores 2, 4 e 6 são pares; apenas 4 e 6 são estritamente maiores que 2; a interseção dos três conjuntos é vazia, correspondendo à alternativa D), alimentando de forma enxuta as etapas subsequentes.

Concluída a etapa B.4, o fluxo verifica se ainda existem tarefas pendentes na fila. Em caso afirmativo, inicia-se novo ciclo em B.1 com contexto reinicializado; esgotada a fila, o controle avança para a macrofase C.

---

## C. Criação da Resposta Final (Etapas C.1 a C.3)

A terceira macrofase não tem equivalente direto no *Ralph Wiggum Loop* original de desenvolvimento de software. Seu papel é auditar se o conjunto de resultados vigentes atende integralmente aos critérios gerais da solicitação, acionar investigações ou revisões corretivas quando necessário e redigir a resposta final com fidelidade estrita ao que foi verificado.

### 1. Verificação global de suficiência e consistência (C.1)

A etapa C.1 avalia exclusivamente os resultados em estado **vigente** no livro de resultados, o registro auditável de revisões aplicadas e confirmadas, os critérios gerais estabelecidos em A.1 e a memória transversal de aprendizados (fornecida apenas como referência auxiliar, sendo vedado utilizá-la como cobertura substitutiva de um critério):

$$\text{\textit{Resultados Vigentes}} + \text{\textit{Histórico de Revisões}} + \text{\textit{Critérios Gerais (A.1)}} + \text{\textit{Aprendizados (Ref.)}} + \text{\textit{Instrução C.1}} \longrightarrow \text{\textit{Decisão Global (Aprovado / Reprovado)}}$$

A auditoria global cumpre duas funções complementares: verificar a **suficiência de conteúdo** para responder integralmente ao pedido (distinguindo lacunas reais de conteúdo de aspectos puramente de redação ou formatação, delegados a C.3) e inspecionar a **consistência da união** entre as tarefas executadas em janelas isoladas, buscando contradições sobre o mesmo objeto, erros identificáveis subjacentes a uma escolha, igualdades indevidas ou correspondências ausentes com as alternativas. Em caso de aprovação, o conjunto exato de resultados vigentes e aprendizados avaliados é congelado em um **registro consolidado imutável** que servirá de base única para a resposta final; em caso de reprovação, o fluxo aciona a etapa C.2 com o diagnóstico das pendências.

### 2. Planejamento adicional e revisão corretiva (C.2)

Quando C.1 reprova o conjunto vigente, a etapa C.2 elabora tarefas complementares ou **tarefas revisoras** voltadas a sanar as lacunas ou contradições apontadas. Para conter o crescimento de contexto e manter alinhamento ao pedido original, C.2 recebe a pergunta original, os critérios gerais não atendidos, o diagnóstico de C.1, resumos compactos dos resultados armazenados (enunciado e conclusão de cada tarefa, em vez dos desenvolvimentos integrais), o histórico de revisões (incluindo resultados suspensos aguardando revalidação) e a memória de aprendizados:

$$\text{\textit{Pergunta Original}} + \text{\textit{Critérios Pendentes}} + \text{\textit{Diagnóstico C.1}} + \text{\textit{Resumos de Resultados}} + \text{\textit{Histórico de Revisões}} + \text{\textit{Aprendizados}} + \text{\textit{Instrução C.2}} \longrightarrow \text{\textit{Novas Tarefas / Tarefas Revisoras}}$$

Além de planejar tarefas adicionais com dependências lógicas, C.2 pode designar tarefas revisoras explícitas para reinvestigar resultados já aprovados em B.1 e B.2, sem prejulgar qual conclusão anterior está incorreta. As novas tarefas ingressam na fila da macrofase B — sujeitas aos tetos globais de até **duas rodadas de planejamento adicional** e **doze tarefas acumuladas por sessão** —, retornando obrigatoriamente à auditoria global em C.1 após concluídas.

### 3. Síntese fiel da resposta final (C.3)

Aprovado o conjunto em C.1, a etapa C.3 redige a resposta final ao usuário a partir exclusivamente do registro consolidado imutável homologado em C.1 — assegurando que nenhuma alteração posterior de estado possa contaminar a entrega —, dos critérios gerais de A.1 e da memória transversal de aprendizados, utilizada apenas para conferência literal de identificadores e alternativas do enunciado:

$$\text{\textit{Registro Consolidado (C.1)}} + \text{\textit{Critérios Gerais (A.1)}} + \text{\textit{Aprendizados (Conf. Literal)}} + \text{\textit{Instrução C.3}} \longrightarrow \text{\textit{Resposta Final}}$$

A síntese veda a introdução de qualquer novo raciocínio analítico e incorpora um **protocolo interno de checagem de fidelidade em sete pontos**: (1) cobertura integral de cada parte do pedido sobre conteúdo aprovado; (2) preservação fiel de sentido, sinais, unidades, condições e qualificadores; (3) distinção transparente entre valor calculado e escolha aprovada por aproximação ou melhor ajuste; (4) correspondência literal exata de identificadores frente às anotações do enunciado; (5) respeito à fronteira entre conferência literal e seleção analítica (proibindo novas decisões); (6) coerência entre eventual justificativa apresentada e a conclusão final; e (7) revisão final de todos os identificadores escritos e do formato exigido pelo usuário ou protocolo de avaliação.

> **Exemplo (C.3):** Com as quatro tarefas aprovadas em C.1, o registro consolidado estabelece que a interseção dos conjuntos é vazia e corresponde à opção de negação das alternativas numéricas. Após conferir o identificador literal registrado no enunciado (*D) Nenhuma das anteriores*), C.3 apresenta **D) Nenhuma das anteriores** no formato solicitado, encerrando a execução sem expor etapas internas do *harness*.
