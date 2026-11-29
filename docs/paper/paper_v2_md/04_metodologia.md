# III. Metodologia: Adaptação do *Ralph Wiggum Loop*

A adaptação do *Ralph Wiggum Loop*~\cite{ghuntley2025ralph} para a resolução generalista de perguntas em linguagem natural preserva dois princípios estruturais da formulação original: a decomposição em tarefas menores executadas em janelas de contexto limpas (*Fresh Context*) e a verificação iterativa orientada a critérios de aceite, mas com reformulações conceituais relevantes. Na engenharia de software, o objetivo final é um produto, o qual é construído de maneira incremental em um repositório versionado e cada história de usuário dispõe de testes determinísticos como fonte da verdade e objetivo de validação. Em perguntas abertas ou de múltipla escolha, não há código a entregar nem suíte de testes executáveis. Nesse contexto, propomos a conversão das histórias de usuários em tarefas divididas em etapas de planejamento, execução e validação do raciocínio, a verificação passa a depender de critérios semânticos e técnicos avaliados pelo próprio modelo, e torna-se indispensável uma fase final dedicada a consolidar os resultados aprovados em uma resposta coesa e fiel ao enunciado.

A [FIGURA 2: Fluxo conceitual do Ralph Wiggum Loop adaptado em três macrofases (Planejamento, Execução em Loop e Criação da Resposta Final), destacando a reinicialização de contexto entre etapas, os repositórios explícitos de resultados e aprendizados e os limites de execução sob política fail-closed] apresenta a visão geral da arquitetura proposta. O fluxo organiza-se em três macrofases: **A. Planejamento**, **B. Execução em Loop** e **C. Criação da Resposta Final**. Cada fase alimenta um dos repositórios explícitos de estado que medeiam a comunicação entre as diferentes janelas de contexto: o **registro de resultados aprovados**, responsável por manter o ciclo de vida auditável das conclusões aprovadas, e a **memória de aprendizados pontuais**, responsável por propagar fatos parciais e dados literais do enunciado com rastreabilidade de origem.

[FIGURA 2: Fluxo conceitual do Ralph Wiggum Loop adaptado — alinhado à Figura 1 do artigo resumido e ao diagrama atualizado em `docs/paper/diagrams/ralph_loop_desenho.excalidraw`]

Para ilustrar de forma didática a mecânica de cada etapa sem introduzir sobrecarga de domínio específico, adota-se ao longo desta seção o exemplo simplificado abaixo (enquanto rastros completos de execuções reais dos experimentos são examinados na Seção~VI.C):

> **Exemplo de referência (Entrada do usuário):**
> *Qual dos seguintes números é simultaneamente primo, par e maior que 2?*
> A) 2  B) 4  C) 6  D) Nenhuma das anteriores

---

## A. Planejamento

A macrofase de Planejamento é o início de todo o fluxo, entendendo o input do usuário e transformando-o em um plano de raciocínio verificado antes que qualquer tarefa ingresse na execução. Ela é composta por **quatro subetapas sequenciais**, formando um ciclo interno de auditoria semântica entre a proposição do plano (A.2) e sua validação (A.3), seguido pelo registro inicial dos dados literais do enunciado (A.4).

### 1. Definição dos critérios de aceite gerais (A.1)

Essa etapa representa uma adição em relação ao paradigma original. No contexto de engenharia de software, cada tarefa concluída resultava em um commit que preservava o progresso diretamente no repositório, de modo que, ao término de todas as histórias de usuário, o produto final já estava pronto. No fluxo adaptado, entretanto, a conclusão isolada de subtarefas não entrega automaticamente uma resposta consolidada ao usuário, a etapa A.1 estabelece o contrato global que a resposta final deverá satisfazer como o conteúdo obrigatório a determinar, idioma de saída, o formato de apresentação e as restrições reais declaradas no pedido. Por princípio de fidelidade, diretrizes genéricas de clareza não autorizam inventar limites artificiais de extensão nem converter justificativas opcionais em exigências obrigatórias.

Os critérios resultantes são mantidos pelo orquestrador, separadamente da memória de aprendizados pontuais, para orientar a auditoria de cobertura do plano em A.3, a avaliação global de suficiência em C.1 e a redação final em C.3.

> **Exemplo (A.1):** Para o enunciado de referência, A.1 estabelece que a resposta final deve: (i) ser redigida em Português do Brasil; (ii) determinar inequivocamente qual alternativa atende simultaneamente às condições de ser primo, par e maior que 2; e (iii) apresentar correspondência com uma das alternativas oferecidas (A a D), respeitando o formato solicitado.

### 2. Quebra em tarefas de objetivo único com critérios de aceite individua (A.2)

A etapa A.2 é responsavel por decompor o input do usuário em uma sequência ordenada de tarefas de objetivo único. Cada tarefa possui identificação própria, descrição autossuficiente, pelo menos um critério de aceite e, quando necessário, dependências lógicas explícitas em relação a tarefas anteriores. A ideia central é que a saída de A.2 construa um **plano candidato** que ainda não entra na fila de execução: sua aprovação depende da auditoria independente da etapa A.3.

A formulação do plano obedece a cinco princípios de projeto destinados a prevenir ambiguidades e vieses precoces: (i) evitar especificações redundantes de entradas e saídas que compitam com os critérios de aceite; (ii) assegurar que os critérios de uma mesma tarefa sejam **complementares entre si**, nunca mutuamente exclusivos; (iii) exigir que toda tarefa apresente resultado acompanhado de **explicação fundamentada** (fórmulas, substituições com unidades, convenções ou justificativa lógica), tornando o raciocínio auditável na verificação local; (iv) preservar **neutralidade epistêmica**, mantendo conclusões, valores, classificações e ordenações em aberto no enunciado das tarefas e dos critérios, sem antecipar respostas; e (v) permitir dependências lógicas explícitas entre tarefas, mediadas pela memória de aprendizados, sem violar o princípio do objetivo único.

Quando um plano candidato é reprovado em A.3, a etapa A.2 é reexecutada em uma **nova janela de contexto**, recebendo exclusivamente a pergunta original, o último plano reprovado e o diagnóstico da reprovação. Para evitar ciclos repetitivos quando a sessão opera sob geração determinística (temperatura base nula), a revisão de planos adota **escalonamento progressivo de temperatura**: o primeiro candidato usa a temperatura base da sessão; o segundo eleva-a a um patamar intermediário ($0{,}5$); e os candidatos subsequentes, do terceiro ao quinto, operam em regime exploratório mais amplo ($1{,}0$).

> **Exemplo (A.2):** Para o enunciado de referência, um plano candidato adequado define quatro tarefas: T1 (identificar, com justificativa, quais valores dentre 2, 4 e 6 são primos), T2 (identificar quais são pares), T3 (identificar quais são estritamente maiores que 2) e T4 (dependente de T1, T2 e T3, determinar a interseção dos três conjuntos e mapear o resultado às alternativas A–D, com explicação). Cada tarefa combina critérios complementares que exigem justificativa e delimitam estritamente o seu escopo analítico.

### 3. Validação semântica da decomposição (A.3)

Na formulação inicial do fluxo, o plano gerado em A.2 seguia diretamente para a execução. Contudo, testes preliminares mostraram que o modelo frequentemente descumpria as diretrizes de decomposição, omitia restrições do enunciado ou introduzia premissas e conclusões antecipadas nos próprios critérios de aceite. Como a verificação local da fase seguinte se apoia nesses critérios, uma especificação defeituosa fazia com que respostas corretas fossem repetidamente reprovadas por não satisfazerem exigências equivocadas comprometendo a convergência da execução. Diante desse comportamento, incorporou-se a etapa A.3 como um auditor independente, executado em janela limpa e na temperatura base da sessão, que confronta o plano candidato com a pergunta original (referência soberana) e com os critérios gerais de A.1 antes que qualquer tarefa seja executada.

A auditoria avalia o plano segundo uma **rubrica fixa de sete princípios**:
1. **Fidelidade:** preservação integral de referentes, unidades, relações temporais, condições simultâneas e restrições do enunciado, sem omissão de premissas nem troca de grandezas;
2. **Neutralidade:** ausência de resultados, classificações, comparações ou prioridades antecipadas que não constem no pedido original;
3. **Aplicabilidade:** previsão explícita de verificação ou justificativa para toda fórmula ou método planejado;
4. **Qualidade dos critérios:** verificabilidade objetiva, complementaridade interna e exigência de resultado fundamentado;
5. **Coerência:** delimitação clara de escopo, ordem executável e validade das dependências lógicas declaradas;
6. **Cobertura:** suficiência do conjunto de tarefas, incluindo sua integração para alcançar a determinação pedida, reservando à síntese final apenas a redação e a conferência literal;
7. **Necessidade:** eliminação de tarefas burocráticas, redundantes ou dedicadas apenas a copiar dados ou formatar marcadores finais.

Em caso de reprovação, A.3 emite um diagnóstico estruturado identificando a tarefa, o critério afetado, o defeito bloqueante e o ajuste investigativo necessário, devolvendo o fluxo a A.2 até o limite de **cinco planos candidatos**. Caso o limite se esgote sem aprovação, a sessão encerra-se sob **política de encerramento seguro (*fail-closed*)**, recusando-se a executar um plano inválido. Somente após aprovação em A.3 o plano é confirmado uma única vez na fila de execução.

### 4. Extração de aprendizados iniciais do enunciado (A.4)

Com o plano de ação estruturado e validado, a etapa A.4 executa em janela isolada recebendo **exclusivamente a pergunta original**, sem acesso aos critérios de A.1 nem às tarefas de A.2. Sua função é registrar dados literais e atômicos presentes no enunciado: valores numéricos acompanhados de unidades, alternativas literais com suas letras, fórmulas fornecidas, tabelas, definições e condições simultâneas, sem efetuar cálculos, conversões ou deduções. Esses registros pré-populam a **memória de aprendizados pontuais** com marcação explícita de origem vinculada ao enunciado antes do início da primeira tarefa. Esse mecanismo protege a integridade factual sob o regime de *Fresh Context*, evitando que a omissão de um detalhe na descrição de uma subtarefa provoque perda de informação. Quando o enunciado não contém dados específicos a destacar, a lista vazia constitui saída válida.

> **Exemplo (A.4):** Para o enunciado de referência, A.4 registra nos aprendizados pontuais:
> - *(Origem: Enunciado)* Alternativas: A) 2; B) 4; C) 6; D) Nenhuma das anteriores.
> - *(Origem: Enunciado)* Condições exigidas simultaneamente: ser primo, ser par e ser maior que 2.

---

## B. Execução em Loop

A macrofase de Execução em Loop preserva a estrutura iterativa do paradigma original, mas adapta o mecanismo de conclusão de cada unidade de trabalho. Na formulação original, a conclusão de uma história de usuário é verificada por meio da execução de testes automatizados e da análise dos critérios de aceite associados ao código produzido. No fluxo adaptado, como não há código a ser testado, o modelo resolve a tarefa selecionada e, em seguida, verifica se o resultado satisfaz os critérios de aceite individuais definidos no planejamento (A.2) e a validade técnica exigida pelo *harness*. Caso algum critério não seja atingido, a tarefa é refeita até que todos sejam satisfeitos ou até o limite de tentativas. Para conter o *context rot*~\cite{hong2025context}, cada tarefa, bem como cada etapa dentro do loop, inicia em uma janela de contexto limpa (*Fresh Context*), recebendo do histórico anterior apenas os aprendizados pontuais registrados (política detalhada na Seção~III.D).

### 1. Seleção e resolução da tarefa (B.1)

A cada ciclo, a próxima tarefa pendente na fila é selecionada e iniciada em uma **janela de contexto vazia**. A etapa B.1 recebe apenas a descrição da tarefa, o seu **conjunto efetivo de critérios** (os critérios definidos no planejamento acrescidos dos critérios invariantes do *harness*), os aprendizados pontuais acumulados com indicação de origem de cada fato, eventuais resultados prévios explicitamente submetidos à revisão (quando a tarefa origina-se de C.2) e, a partir da segunda tentativa, o registro estruturado das tentativas reprovadas anteriores e dos respectivos motivos de rejeição.

Para cada tarefa, B.1 produz duas informações complementares: o desenvolvimento completo do raciocínio (necessário para a auditoria técnica em B.2) e uma conclusão resumida (que permite consultas compactas em etapas posteriores), além de vereditos fundamentados (**confirmado** ou **substituído**) quando se trata de uma tarefa revisora. A resolução admite tanto resultados exatos quanto aproximações ou escolhas por melhor ajuste devidamente justificadas, desde que o caráter aproximado seja declarado explicitamente, sem apresentar um valor aproximado como igualdade exata. Em retentativas após reprovação de B.2, B.1 inicia em janela nova com temperatura elevada ($1{,}0$), orientada a enfrentar diretamente a objeção apontada preservando conclusões válidas não refutadas.

> **Exemplo (B.1 — Tarefa T1):** Em janela limpa contendo apenas os dois aprendizados iniciais do enunciado, B.1 resolve T1 verificando os divisores de 2, 4 e 6 e produz a conclusão autossuficiente: *"Entre as alternativas numéricas (2, 4, 6), apenas o número 2 é primo, pois admite exatamente dois divisores positivos distintos (1 e 2), enquanto 4 (divisível por 2) e 6 (divisíveis por 2 e 3) são compostos."*

### 2. Verificação local de critérios e validade técnica (B.2)

A etapa B.2 verifica os resultados preliminares da etapa anterior e executa, em uma nova janela de contexto, retornando à temperatura base da sessão, para auditar a resolução preliminar frente ao **conjunto efetivo de critérios** da tarefa. Além dos critérios formulados durante o planejamento, o *harness* impõe deterministicamente dois critérios invariantes que o planejador não pode omitir nem sobrescrever:

- **Critério obrigatório de validade técnica (em toda tarefa):** exige que a resolução seja tecnicamente defensável para o objetivo proposto, premissas fornecidas ou justificadas sem tratar hipóteses como fatos, preservação de referencias, aplicabilidade do método adotado, verificação efetiva da explicação, coerência entre cálculo, texto e conclusão, e simetria de evidência ao comparar candidatos;
- **Critério obrigatório de verificação de revisão (em tarefas revisoras criadas por C.2):** exige que cada resultado sob auditoria receba exatamente um veredito (**confirmado** ou **substituído**) efetivamente demonstrado pela investigação, vedando substituições motivadas apenas por recência ou reformulação estilística.

Para garantir enquadramento preciso do escopo, B.2 recebe a descrição da tarefa, a resolução preliminar, os critérios de aceite, eventual proposta de revisão e a memória de aprendizados (utilizada estritamente para conferência factual de dados, nunca como critério de aceite adicional).

A aprovação exige o atendimento simultâneo tanto dos critérios definidos no planejamento quanto dos critérios fixos impostos pelo harness; assim, mesmo que uma resposta cumpra todos os critérios planejados em A.2, ela ainda será reprovada caso apresente falha de validade técnica. Os critérios invariantes de validade técnica e de revisão são avaliados de maneira independente. Diante de qualquer critério não atendido, B.2 aponta a falha concreta e indica o ponto a ser investigado sem fornecer a resposta corrigida, devolvendo a tarefa para nova tentativa em B.1 (em janela limpa e com temperatura $1{,}0$). O ciclo admite até **cinco tentativas por tarefa**; a quinta reprovação encerra imediatamente a sessão sob política *fail-closed*, sem promover soluções rejeitadas.

> **Exemplo (B.2 — Tarefa T2, cenário de reprovação e recuperação):** Suponha que, na primeira tentativa de T2 (*identificar números pares*), o modelo extrapole o escopo e antecipe a resposta final afirmando que *"como apenas 2 é primo e não é maior que 2, a resposta é D"*. Em janela isolada, B.2 reconhece a validade da verificação de paridade, mas reprova a tentativa por violação de escopo. O *harness* abre então uma nova janela para a segunda tentativa de B.1, fornece o resumo da tentativa rejeitada com o diagnóstico de B.2 e eleva a temperatura para $1{,}0$. O modelo refaz T2 restrito à divisibilidade por 2 (concluindo que 2, 4 e 6 são pares), e uma nova chamada isolada de B.2 (na temperatura base) aprova todos os critérios, incluindo a validade técnica.

### 3. Persistência no registro de resultados aprovados e sincronização de estado (B.3)

Aprovada a tarefa em B.2, a etapa B.3 consolida deterministicamente o resultado aprovado, sem nova chamada ao modelo de linguagem, no **registro de resultados aprovados**, todo o ruído gerado pelos ciclos de tentativa anteriores (incluindo respostas reprovadas, histórico de verificações e feedback intermediário) é descartado. Em vez de atuar como um repositório meramente cumulativo, o registro de resultados aprovados administra um ciclo de vida auditável em três estados para cada tarefa: **vigente** (ativo para verificação global e síntese final), **substituído** (retirado do conjunto ativo após revisão, mas preservado no histórico para rastreabilidade) e **aguardando revalidação** (suspenso temporariamente por depender de uma conclusão substituída). Quando a tarefa recém-aprovada é revisora, seus vereditos são aplicados **atomicamente**: resultados marcados como substituídos deixam o estado vigente e todos os seus dependentes lógicos transitivos passam a aguardar revalidação; resultados confirmados permanecem ou retornam ao estado vigente, com registro de confirmação para evitar reabertura cíclica de conflitos já resolvidos. De forma sincronizada, a memória de aprendizados pontuais retira fatos cujas fontes deixaram de ser vigentes, ou os restaura em caso de confirmação, preservando incondicionalmente os dados literais extraídos do enunciado em A.4.

### 4. Extração de aprendizados pontuais (B.4)

Os aprendizados pontuais funcionam como as “anotações internas” do fluxo de raciocínio: são fatos secos, objetivos e autossuficientes descobertos durante a execução de uma tarefa que servem para guiar as etapas subsequentes sem carregar o histórico completo nem conceitos óbvios ou redundantes. Logo após B.3, a etapa B.4 executa em janela própria e isolada, sem herdar a transcrição bruta de B.1, recebendo a descrição da tarefa, o resultado aprovado, o histórico estruturado das tentativas e vereditos e os aprendizados já registrados (para evitar repetições). Embora seu papel principal seja prover insumos para as tarefas seguintes dentro da Execução em Loop, esses registros também permanecem disponíveis como apoio referencial na Criação da Resposta Final, sem jamais substituir os resultados aprovados.

Para cada aprendizado o modelo compila exclusivamente fatos concretos descobertos durante as tentativas (aprovadas ou não), registrando-os em formato de tópicos sucintos e secos, sem justificativas ou descrições narrativas de processo. O aprendizados são estruturados da seguite forma: o **fato compacto** (nomeando explicitamente objeto, grandeza, valor, unidade, sinal, condições ou caráter aproximado) e uma **breve descrição** que o sustenta. Valores refutados em tentativas rejeitadas, instruções operacionais, critérios de aceite e relatos procedimentais são vedados. Quando uma tarefa restabelece de forma independente um fato já presente na memória, a nova fonte de procedência é associada ao registro existente.

> **Exemplo (B.4 — Tarefas T1 a T4):** Após a aprovação de T1, B.4 registra um único fato novo autossuficiente: *(Origem: T1) Entre 2, 4 e 6, somente o número 2 é primo, pois 4 e 6 possuem divisores próprios além de 1 e si mesmos.* Ao término de T2, T3 e T4, cada ciclo incorpora apenas sua contribuição específica (todos os valores 2, 4 e 6 são pares; apenas 4 e 6 são estritamente maiores que 2; a interseção dos três conjuntos é vazia, correspondendo à alternativa D), alimentando de forma enxuta as etapas subsequentes.

Concluída a etapa B.4, o fluxo verifica se ainda existem tarefas pendentes na fila. Em caso afirmativo, inicia-se novo ciclo em B.1 com contexto reinicializado; esgotada a fila, o controle avança para a macrofase C.

---

## C. Criação da Resposta Final

A terceira macrofase constitui uma adição exclusiva do fluxo adaptado, sem correspondência direta na formulação original. No Ralph Wiggum Loop concebido para engenharia de software, o produto final é o próprio código implementado e versionado ao longo das histórias; não há, portanto, necessidade de uma etapa posterior de síntese. No fluxo adaptado, porém, os resultados das tarefas individuais são fragmentos de raciocínio que precisam ser consolidados em uma resposta coesa, completa e fiel ao enunciado.

Após o encerramento da Execução em Loop, o modelo reúne os resultados vigentes e verifica se eles são suficientes e internamente consistentes para satisfazer todos os critérios de aceite gerais definidos no planejamento (A.1). Se todos forem atendidos, a resposta final é construída e retornada ao usuário. Caso contrário, o fluxo aciona uma etapa de Planejamento Adicional, na qual são criadas novas tarefas complementares ou tarefas revisoras para sanar as lacunas e contradições identificadas, retornando à Execução em Loop antes de produzir a saída final.

### 1. Verificação global de suficiência e consistência (C.1)

A etapa C.1 avalia exclusivamente os resultados em estado **vigente** no registro de resultados aprovados, o registro auditável de revisões aplicadas e confirmadas, os critérios gerais estabelecidos em A.1 e os aprendizados pontuais (fornecidos apenas como referência auxiliar, sendo vedado utilizá-los como cobertura substitutiva de um critério).

A auditoria global cumpre duas funções complementares: verificar a **suficiência de conteúdo** para responder integralmente ao pedido e inspecionar a **consistência da união** entre as tarefas executadas em janelas isoladas, buscando contradições sobre o mesmo objeto, erros identificáveis subjacentes a uma escolha, igualdades indevidas ou correspondências ausentes com as alternativas. Em caso de aprovação, o conjunto exato de resultados vigentes e aprendizados avaliados é congelado em um **registro consolidado imutável** que servirá de base única para a resposta final; em caso de reprovação, o fluxo aciona a etapa C.2 com o diagnóstico das pendências.

### 2. Planejamento adicional e revisão corretiva (C.2)

Quando os critérios gerais não são atendidos, o Planejamento Adicional funciona como uma extensão da fase A.2, a etapa C.2 atua de forma cirúrgica para suprir as lacunas apontadas pela verificação global, elaborando tarefas complementares ou **tarefas revisoras** voltadas a sanar as lacunas ou contradições apontadas. Para conter o crescimento de contexto e manter alinhamento ao pedido original, C.2 recebe a pergunta original, os critérios gerais não atendidos, o diagnóstico de C.1, resumos compactos dos resultados armazenados (enunciado e conclusão de cada tarefa, em vez dos desenvolvimentos integrais), o histórico de revisões (incluindo resultados suspensos aguardando revalidação) e a memória de aprendizados.

Além de planejar tarefas adicionais com dependências lógicas, C.2 pode designar tarefas revisoras explícitas para reinvestigar resultados já aprovados em B.1 e B.2, sem prejulgar qual conclusão anterior está incorreta. As novas tarefas ingressam na fila da macrofase B, sujeitas aos tetos globais de até **duas rodadas de planejamento adicional** e **doze tarefas acumuladas por sessão**, retornando obrigatoriamente à auditoria global em C.1 após concluídas.

> **Exemplo (C.2 — cenário hipotético de reprovação em C.1):** Suponha que o planejamento inicial tivesse gerado apenas T1 (primos), T2 (pares) e T3 (maiores que 2), omitindo a integração entre os três conjuntos. Ao avaliar os resultados vigentes em C.1, a verificação global reprovaria o conjunto por não haver determinação explícita da interseção das condições. Acionada, a etapa C.2 criaria então uma tarefa complementar — **T4** (dependente de T1, T2 e T3): *"A partir dos conjuntos já identificados (primos: $\{2\}$; pares: $\{2, 4, 6\}$; maiores que 2: $\{4, 6\}$), determinar quais números satisfazem simultaneamente as três condições e associar o resultado às alternativas A–D, com justificativa."* — acompanhada de critérios individuais próprios. Essa nova tarefa retorna à Execução em Loop, é resolvida em janela limpa com os aprendizados de T1–T3 (obtendo interseção vazia, alternativa D) e, após aprovação em B.2, devolve o fluxo a C.1, que agora aprova o conjunto completo e libera a síntese final em C.3.

### 3. Síntese fiel da resposta final (C.3)

Aprovado o conjunto em C.1, a etapa C.3 redige a resposta final ao usuário a partir exclusivamente do registro consolidado imutável homologado em C.1, assegurando que nenhuma alteração posterior de estado possa contaminar a entrega, dos critérios gerais de A.1 e dos aprendizados pontuais, utilizados apenas para conferência literal de identificadores e alternativas do enunciado.

A síntese veda a introdução de qualquer novo raciocínio analítico e incorpora um **protocolo interno de checagem de fidelidade em sete pontos**: (1) cobertura integral de cada parte do pedido sobre conteúdo aprovado; (2) preservação fiel de sentido, sinais, unidades, condições e qualificadores; (3) distinção transparente entre valor calculado e escolha aprovada por aproximação ou melhor ajuste; (4) correspondência literal exata de identificadores frente às anotações do enunciado; (5) respeito à fronteira entre conferência literal e seleção analítica (proibindo novas decisões); (6) coerência entre eventual justificativa apresentada e a conclusão final; e (7) revisão final de todos os identificadores escritos e do formato exigido pelo usuário ou protocolo de avaliação.

> **Exemplo (C.3):** Com as quatro tarefas aprovadas em C.1, o registro consolidado estabelece que a interseção dos conjuntos é vazia e corresponde à opção de negação das alternativas numéricas. Após conferir o identificador literal registrado no enunciado (*D) Nenhuma das anteriores*), C.3 apresenta **D) Nenhuma das anteriores** no formato solicitado, encerrando a execução sem expor etapas internas do *harness*.

---

## D. Políticas Operacionais e Mecanismos de Contenção

Para viabilizar a execução controlada e reproduzível do fluxo acima, quatro decisões operacionais governam transversalmente todas as macrofases:

1. **Isolamento de contexto e padronização instrucional em inglês:** toda transição entre subetapas (A.1 a C.3), toda troca de tarefa e toda retentativa após reprovação abrem uma janela de conversação limpa (*Fresh Context*), descartando o histórico bruto anterior. A única exceção controlada ocorre na recuperação imediata de saída estruturalmente malformada dentro de uma mesma chamada. Além disso, todas as instruções internas das dez etapas foram padronizadas em **inglês** — com base em evidências de maior estabilidade inferencial em cenários multilíngues~\cite{shi2023multilingualcot, liu2025contentformat} — preservando o idioma original do usuário na resposta final via A.1 e C.3. Como contrapartida, o detalhamento de rubricas e checagens resultou em instruções extensas (de aproximadamente $670$ palavras em A.1/A.4 até $2.300$ em B.1 e $3.050$ em B.2), estabelecendo um piso elevado de *tokens* de entrada a cada nova janela (quantificado na Seção~V).
2. **Contrato estruturado de saída e recuperação de defeitos:** para que transições, dependências, revisões e decisões de aprovação sejam processadas de forma determinística, todas as etapas comunicam-se com o modelo por meio de saída estruturada (JSON). A validação aplica um reparo sintático estritamente conservador (limitado a delimitadores finais ausentes quando não há truncamento de geração, sem jamais fabricar campos ou alterar vereditos), verifica integridade de esquema, referências e coerência lógica entre decisão e critérios, e classifica eventuais recusas em erro sintático, violação de contrato ou truncamento — acionando até **duas chamadas corretivas** na mesma janela com temperatura $1{,}0$.
3. **Limites operacionais, temperatura dinâmica e política *fail-closed*:** para impedir ciclos infinitos e explosão de custos, o *harness* impõe limites rígidos combinados a uma política estritamente ***fail-closed***: ao atingir qualquer teto ou esgotar a recuperação estrutural, a sessão encerra-se explicitamente sem entregar resposta final, evitando promover soluções não verificadas. A [TABELA I: Mecanismos de contenção operacional, limites de orçamento e política dinâmica de temperatura do harness] consolida esses limites e a política de escalonamento de temperatura adotada para romper repetições determinísticas quando a temperatura base é nula ($0{,}0$). Observa-se ainda que, na configuração avaliada, cada chamada individual herda todo o saldo remanescente do orçamento global de *tokens* e o limite temporal de $600\text{ s}$ é verificado apenas entre chamadas (controle não preemptivo) — aspecto retomado na análise de falhas da Seção~VI.B.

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
