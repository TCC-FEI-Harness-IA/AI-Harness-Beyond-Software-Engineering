# VI. Resultados Experimentais

Os resultados apresentados nesta seção foram apurados diretamente sobre os registros integrais das três baterias experimentais executadas em novembro de 2026, abrangendo 743 questões pareadas e 1.494 execuções individuais com o modelo DeepSeek-V4-Flash-0731 (raciocínio nativo desativado, temperatura base $0{,}0$ e teto de sessão de $1.000.000$ de *tokens*).

---

## A. Integridade e Cobertura das Baterias Experimentais

Antes da análise comparativa, registram-se com transparência três condições de cobertura identificadas na auditoria dos dados brutos:

- **Vestibulares brasileiros:** encerrada com **268 de 270** questões pareadas concluídas em ambos os fluxos; duas questões (uma de Física do ITA 2025 e uma de Matemática do ENEM 2024) foram interrompidas antes do término do fluxo orquestrado e ficaram fora do pareamento.
- **MMLU:** concluída integralmente nas **285 de 285** questões pareadas (57 disciplinas $\times$ 5). A auditoria temporal revelou, porém, que a execução original atingiu o limite de créditos da conta no provedor de API após aproximadamente 115 questões, sendo cerca de 170 itens retomados em seguida mediante reexecução seletiva. Uma única questão (de matemática universitária) permaneceu sem reexecução no braço orquestrado, preservando o bloqueio de crédito do provedor como 1 das 3 falhas operacionais contabilizadas no MMLU.
- **GPQA Diamond:** encerrada com **190 de 198** questões pareadas; oito questões de Química foram interrompidas antes da conclusão do pareamento (seis com execução apenas na inferência direta e duas sem conclusão em nenhum fluxo).

As 10 questões sem par completo (2 de Vestibulares e 8 do GPQA) não receberam imputação de acerto ou erro; portanto, a avaliação completa corresponde rigorosamente aos **743 pares disponíveis**.

---

## B. Desempenho Global: Avaliação Completa versus Pares sem Falha

A [TABELA III: Acurácia pareada na avaliação completa versus pares sem falha nos três benchmarks e no conjunto agregado] resume o desempenho pareado por conjunto e no agregado, enquanto a [FIGURA 4: Comparação da diferença de acurácia pareada entre o Ralph Wiggum Loop adaptado e a inferência direta, com e sem falhas, no agregado global e nos três benchmarks] ilustra a inversão de sinal provocada pelas falhas operacionais.

[TABELA III: Acurácia pareada na avaliação completa versus pares sem falha nos três benchmarks e no conjunto agregado]

| Conjunto (*Benchmark*) | $N$ pareado | Direta (Todas) [IC 95%] | Orquestrada (Todas) [IC 95%] | $\Delta$ (Todas) | Falhas (D / O) | $N$ sem falha | Direta (Sem falha) | Orquestrada (Sem falha) | $\Delta$ (Sem falha) | $+$Resg / $-$Regr (Sem falha) | McNemar $p$ (Todas / Sem falha) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Vestibulares** | 268 / 270 | 95,52% [92,3–97,4] | 95,15% [91,9–97,1] | $-0{,}37$ p.p. | 1 / 7 | 260 | 96,15% | **97,69%** | **$+1{,}54$ p.p.** | **$+5$ / $-1$** | 1,000 / 0,219 |
| **MMLU** | 285 / 285 | **89,82%** [85,8–92,8] | 87,02% [82,6–90,4] | $-2{,}81$ p.p. | 0 / 3 | 282 | **90,07%** | 87,94% | $-2{,}13$ p.p. | $+8$ / $-14$ | 0,152 / 0,286 |
| **GPQA Diamond** | 190 / 198 | **73,68%** [67,0–79,4] | 70,53% [63,7–76,6] | $-3{,}16$ p.p. | 1 / 21 | 169 | 72,78% | **79,29%** | **$+6{,}51$ p.p.** | **$+22$ / $-11$** | 0,480 / 0,080 |
| **Agregado Global** | **743** | **87,75%** (652) | 85,73% (637) | $-2{,}02$ p.p. | 2 / 31 | **711** | 88,19% (627) | **89,45%** (636) | $+1{,}27$ p.p. | $+35$ / $-26$ | 0,133 / 0,306 |

[FIGURA 4: Diferença pareada de acurácia entre inferência orquestrada e direta no conjunto global e nos três benchmarks, comparando avaliação completa e pares sem falha — corresponde a `analise/graficos_paper/01_resultado_global_e_benchmarks.svg`]

A comparação entre as duas visões revela três achados centrais:

1. **Na avaliação completa ($N = 743$)**, o *Ralph Wiggum Loop* adaptado apresenta acurácia global inferior à inferência direta: $85{,}73\%$ (IC 95%: $83{,}0\%$–$88{,}1\%$) contra $87{,}75\%$ (IC 95%: $85{,}2\%$–$89{,}9\%$), uma diferença de $\Delta = -2{,}02\text{ p.p.}$ (saldo de $-15$ acertos; McNemar $p = 0{,}133$, não conclusivo a $5\%$). A arquitetura orquestrada corrige $36$ dos $91$ erros da inferência direta (taxa de recuperação de $39{,}6\%$), mas registra $51$ regressões sobre os $652$ acertos da direta ($7{,}8\%$), com $55$ questões erradas por ambos os fluxos ($42$ na mesma alternativa).
2. **Peso dominante das falhas operacionais:** a exclusão dos $32$ pares com falha em pelo menos um fluxo ($30$ falhas exclusivas do *harness*, $1$ em ambos e $1$ exclusiva da inferência direta; total de $31$ falhas no *harness* contra $2$ na direta) remove um saldo líquido de $-24$ acertos para a abordagem orquestrada. Das $51$ regressões observadas na avaliação completa, exatamente **25 ($49{,}0\%$)** decorrem de falhas operacionais *fail-closed* — sendo $17$ das $28$ regressões no GPQA Diamond, $6$ de $7$ nos Vestibulares e $2$ de $16$ no MMLU — e não de alternativa semanticamente pior.
3. **Nos pares sem falha ($N = 711$)**, o sinal do efeito inverte-se no agregado e em dois dos três conjuntos. A abordagem orquestrada atinge $89{,}45\%$ (IC 95%: $87{,}0\%$–$91{,}5\%$) contra $88{,}19\%$ (IC 95%: $85{,}6\%$–$90{,}4\%$) da inferência direta ($\Delta = +1{,}27\text{ p.p.}$; McNemar $p = 0{,}306$, igualmente compatível com zero no agregado), com saldo líquido de $+9$ questões ($35$ resgates sobre $84$ erros da direta, ou $41{,}7\%$ de recuperação, contra $26$ regressões de conteúdo sobre $627$ acertos, ou $4{,}1\%$, correspondendo a uma redução relativa de erro de $10{,}7\%$; ambos erram $49$ itens, dos quais $41$ na mesma alternativa). O ganho concentra-se no **GPQA Diamond** ($+6{,}51\text{ p.p.}$, $22$ resgates contra $11$ regressões, $p = 0{,}080$) e nos **Vestibulares** ($+1{,}54\text{ p.p.}$, $5$ resgates contra $1$ regressão), enquanto o **MMLU** mantém perda mesmo após a remoção das falhas ($-2{,}13\text{ p.p.}$, $8$ resgates contra $14$ regressões).

---

## C. Custo Computacional, Latência e Perfil de Consumo por Etapa

A [TABELA IV: Custo de tokens, latência por questão e número de chamadas ao modelo por conjunto avaliado] sintetiza o consumo computacional e o tempo de execução por bateria, enquanto a [TABELA V: Distribuição agregada de chamadas e consumo de tokens pelas dez etapas do harness] desagrega os $45.653.918$ *tokens* e $9.836$ chamadas consumidos pelo fluxo orquestrado ao longo das etapas A.1 a C.3.

[TABELA IV: Custo de tokens, latência por questão e número de chamadas ao modelo por conjunto avaliado]

| Conjunto | Direta *Tokens* Média $\pm$ DP (Mediana; IQR) | Orquestrada *Tokens* Média $\pm$ DP (Mediana; IQR) | Razão O/D (Mediana) | Direta Tempo (s) Média (Mediana) | Orquestrada Tempo (s) Média (Mediana) | Chamadas Orquestrada Média $\pm$ DP (Mediana) |
|---|---:|---:|---:|---:|---:|---:|
| **Vestibulares** | $733 \pm 371$ ($620$; $545$–$765$) | $56.313 \pm 24.452$ ($51.139$; $36{,}7\text{k}$–$64{,}7\text{k}$) | **$79{,}2\times$** | $2{,}07$ ($1{,}77$) | $39{,}08$ ($35{,}17$) | $12{,}7 \pm 3{,}4$ ($12$) |
| **MMLU** | $335 \pm 168$ ($287$; $250$–$369$) | $45.872 \pm 15.050$ ($45.421$; $31{,}0\text{k}$–$54{,}2\text{k}$) | **$140{,}7\times$** | $1{,}70$ ($1{,}46$) | $36{,}22$ ($32{,}89$) | $11{,}9 \pm 2{,}6$ ($12$) |
| **GPQA Diamond** | $1.888 \pm 13.758^*$ ($732$; $588$–$991$) | $92.044 \pm 59.454$ ($76.538$; $58{,}3\text{k}$–$113{,}4\text{k}$) | **$97{,}1\times$** | $10{,}71^*$ ($3{,}03$) | $92{,}60$ ($57{,}39$) | $16{,}0 \pm 4{,}8$ ($15$) |
| **Total Acumulado** | **$651.365$ *tokens*** | **$45.653.918$ *tokens*** | **$70{,}1\times$ total** | $3.098\text{ s}$ ($1{,}78$) | $38.388\text{ s}$ ($37{,}65$) | **$9.836$ chamadas** |

*\*Nota: a média da inferência direta no GPQA Diamond é fortemente distorcida por um único caso extremo que entrou em geração degenerada consumindo $193.303$ tokens ($29{,}7\%$ de todos os tokens da inferência direta no experimento) e $1.306\text{ s}$; o mesmo item também falhou por estouro de tempo no fluxo orquestrado.*

O sobrecusto computacional imposto pela arquitetura é expressivo. Em razão mediana por questão, o *harness* consome de **$79{,}2\times$** nos Vestibulares e **$97{,}1\times$** no GPQA Diamond até **$140{,}7\times$** no MMLU (onde questões e respostas diretas são curtas, com mediana de $287$ *tokens*, mas o fluxo ainda realiza em mediana $12$ chamadas). Nos $711$ pares sem falha — removendo o *outlier* da inferência direta —, a soma de *tokens* passa de $424.991$ para $41.800.522$, um multiplicador de **$98{,}36\times$** ($76{,}9\times$ em Vestibulares, $99{,}1\times$ no GPQA e $140{,}8\times$ no MMLU), o que equivale a aproximadamente **$4{,}60\text{ milhões}$ de *tokens* adicionais por acerto líquido conquistado** ($1{,}30\text{ milhão}$ no GPQA e $3{,}56\text{ milhões}$ nos Vestibulares; sem ganho líquido no MMLU). A duração mediana global por questão nos pares sem falha elevou-se de **$1{,}75\text{ s}$ para $37{,}24\text{ s}$** ($19{,}1\times$ na soma das durações). Como destaca a [FIGURA 5: Relação entre multiplicador de tokens e ganho de acurácia nos pares sem falha e distribuição de consumo por etapa do harness], maior gasto computacional não garante ganho de acurácia: o MMLU apresenta o maior multiplicador de *tokens* ($140{,}8\times$) acompanhado de perda líquida ($-2{,}13\text{ p.p.}$).

[TABELA V: Distribuição agregada de chamadas e consumo de tokens pelas dez etapas do harness]

| Etapa | Chamadas (% total) | *Tokens* Totais (% total) | Média Entrada / Chamada | Média Saída / Chamada | Observação Operacional |
|---|---:|---:|---:|---:|---|
| A.1 | 744 (7,6%) | 1.140.043 (2,5%) | 1.277 | 255 | Definição de critérios gerais ($\approx 690$ palavras de instrução). |
| A.2 | 928 (9,4%) | 2.985.145 (6,5%) | 2.267 | 950 | Decomposição do plano candidato ($\approx 1.140$ palavras). |
| A.3 | 858 (8,7%) | 2.697.746 (5,9%) | 3.061 | 83 | Auditoria semântica do plano ($\approx 1.250$ palavras). |
| A.4 | 747 (7,6%) | 1.090.729 (2,4%) | 1.236 | 224 | Extração de aprendizados iniciais do enunciado ($\approx 670$ palavras). |
| **B.1** | **1.741 (17,7%)** | **10.246.632 (22,4%)** | **4.574** | **1.311** | Resolução isolada de tarefas ($\approx 2.280$ palavras). |
| **B.2** | **1.773 (18,0%)** | **11.480.601 (25,1%)** | **5.929** | **547** | **Maior consumidora de *tokens* do fluxo** ($\approx 3.050$ palavras). |
| **B.4** | **1.593 (16,2%)** | **7.508.250 (16,4%)** | **4.427** | **286** | Extração de aprendizados parciais ($\approx 1.760$ palavras). |
| C.1 | 725 (7,4%) | 4.758.744 (10,4%) | 6.055 | 509 | **Aprovou 99,2% das execuções** (apenas 6 reprovações em 725 chamadas). |
| C.2 | 8 (0,1%) | 66.924 (0,1%) | 7.445 | 921 | Acionada em **5 de 743 sessões (0,67%)**; revisões aplicadas em apenas **3 sessões (0,40%)** (2 Vestibulares, 1 MMLU, 0 GPQA). |
| C.3 | 719 (7,3%) | 3.679.104 (8,1%) | 4.951 | 166 | Síntese fiel da resposta final ($\approx 1.840$ palavras). |

[FIGURA 5: Relação entre custo relativo em tokens e diferença de acurácia nos pares sem falha — corresponde a `analise/graficos_paper/06_custo_e_ganho_de_acuracia.svg` (podendo ser complementado por painel de consumo por etapa conforme Tabela V)]

A distribuição por etapa ([TABELA V: Distribuição agregada de chamadas e consumo de tokens pelas dez etapas do harness]) revela três gargalos estruturais de eficiência: (i) a **macrofase B concentra $63{,}9\%$ de todo o consumo** (B.2 com $25{,}1\%$, B.1 com $22{,}4\%$ e B.4 com $16{,}4\%$), sendo a verificação local B.2 mais onerosa em *tokens* do que a própria resolução B.1; (ii) o custo é amplamente dominado por **tokens de entrada** devido ao reenvio das instruções extensas a cada janela isolada, atingindo razão entrada/saída superior a $10:1$ em B.2, B.4, C.1 e C.3, e superior a $36:1$ em A.3; e (iii) a verificação global C.1 absorveu **$10{,}4\%$ do orçamento total ($4{,}76\text{ milhões}$ de *tokens*) aprovando $99{,}2\%$ das chamadas**, enquanto o planejamento adicional C.2 foi acionado em apenas $0{,}67\%$ das sessões e o mecanismo de revisão corretiva no registro de resultados aprovados atuou em somente $3$ das $743$ sessões ($0{,}40\%$, nenhuma no GPQA).

---

## D. Análise Condicional: Onde a Abordagem Acerta versus Onde Erra

A estratificação dos dados evidencia que o impacto da orquestração não é homogêneo: o benefício varia de forma sistemática segundo o regime de complexidade, a área do conhecimento, a prova ou disciplina de origem, o esforço de raciocínio demandado da inferência direta e o comportamento dos verificadores internos (A.3 e B.2). A [TABELA VI: Desempenho condicional por regime de complexidade, área do conhecimento, quartis de tokens da inferência direta e variáveis internas de controle] consolida esses recortes, complementados graficamente pelas [FIGURA 6: Diferença de acurácia por área do conhecimento e por origem/nível das questões].

[TABELA VI: Desempenho condicional por regime de complexidade, área do conhecimento, quartis de tokens da inferência direta e variáveis internas de controle]

| Dimensão / Estrato | $N$ (Todas) | Direta (Todas) | Orquestrada (Todas) | $\Delta$ Todas ($p$ nom.) | $N$ (Sem falha) | Direta (Sem falha) | Orquestrada (Sem falha) | $\Delta$ Sem falha | $+$Resg / $-$Regr (Sem falha) | McNemar $p$ nom. (Sem falha) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Regime — Alta Complexidade (GPQA + ITA + UNICAMP)** | 248 | 76,61% | 75,40% | $-1{,}21$ p.p. (0,791) | **224** | 76,34% | **83,48%** | **$+7{,}14$ p.p.** | **$+27$ / $-11$** | **0,0139** |
| **Regime — Geral / Teto (MMLU + ENEM + FUVEST)** | 495 | **93,33%** | 90,91% | **$-2{,}42$ p.p. (0,043)** | **487** | **93,63%** | 92,20% | $-1{,}44$ p.p. | $+8$ / $-15$ | 0,2100 |
| **Área (complementar) — Exatas e tecnologia** | 399 | 84,96% | 83,21% | $-1{,}75$ p.p. (0,418) | **372** | 85,22% | **88,98%** | **$+3{,}76$ p.p.** | **$+26$ / $-12$** | **0,0336** |
| **Área (complementar) — Biológicas e saúde** | 104 | 86,54% | 86,54% | $0{,}00$ p.p. (1,000) | 101 | 87,13% | 89,11% | $+1{,}98$ p.p. | $+5$ / $-3$ | 0,7266 |
| **Área (complementar) — Humanas e sociais** | 230 | **92,61%** | 89,13% | $-3{,}48$ p.p. (0,077) | 228 | **92,98%** | 89,91% | $-3{,}07$ p.p. | $+4$ / $-11$ | 0,1185 |
| **Área (complementar) — Geral / interdisciplinar** | 10 | 100,00% | 100,00% | $0{,}00$ p.p. (1,000) | 10 | 100,00% | 100,00% | $0{,}00$ p.p. | $0$ / $0$ | 1,0000 |
| **Área (original) — Exatas e biológicas (STEM)** | 458 | 85,15% | 83,62% | $-1{,}53$ p.p. (0,473) | **428** | 85,51% | **89,25%** | **$+3{,}74$ p.p.** | **$+30$ / $-14$** | **0,0226** |
| **Quartil *Tokens* Direta — Q1 (menor)** | 188 | 92,0% | 91,0% | $-1{,}1$ p.p. (0,77) | 181 | 92,8% | 92,3% | $-0{,}6$ p.p. | $+4$ / $-5$ | 1,0000 |
| **Quartil *Tokens* Direta — Q2** | 184 | 92,4% | 89,1% | $-3{,}3$ p.p. (0,26) | 177 | 91,5% | 92,1% | $+0{,}6$ p.p. | $+8$ / $-7$ | 1,0000 |
| **Quartil *Tokens* Direta — Q3** | 186 | 85,5% | 84,4% | $-1{,}1$ p.p. (0,83) | 176 | 85,8% | 87,5% | $+1{,}7$ p.p. | $+10$ / $-7$ | 0,6300 |
| **Quartil *Tokens* Direta — Q4 (maior)** | 185 | 81,1% | 78,4% | $-2{,}7$ p.p. (0,49) | 177 | 82,5% | **85,9%** | **$+3{,}4$ p.p.** | $+13$ / $-7$ | 0,2600 |
| **Controle — B.2 sem reprovações (Agregado)** | 695 | 89,06% | 89,35% | $+0{,}29$ p.p. (—) | 679 | 89,40% | **91,31%** | **$+1{,}91$ p.p.** | $+33$ / $-20$ | 0,0984 |
| **Controle — B.2 sem reprovações (GPQA)** | 159 | 75,47% | **79,25%** | $+3{,}78$ p.p. (—) | **149** | 75,17% | **84,56%** | **$+9{,}40$ p.p.** | **$+21$ / $-7$** | **0,0130** |
| **Controle — B.2 com 1 reprovação (Agregado)** | 20 | 55,00% | 55,00% | $0{,}00$ p.p. (1,00) | 20 | 55,00% | 55,00% | $0{,}00$ p.p. | $+2$ / $-2$ | 1,0000 |
| **Controle — B.2 com $\ge 2$ reprovações (Agregado)** | 28 | **78,57%** | **17,86%** | **$-60{,}71$ p.p.** (16 falhas) | 12 | **75,00%** | **41,67%** | **$-33{,}33$ p.p.** | **$0$ / $-4$** | 0,1250 |
| **Controle — A.3 com $\ge 1$ reprovação (Vestibulares)** | 23 | 91,30% | **100,00%** | $+8{,}70$ p.p. (0,50) | 23 | 91,30% | **100,00%** | $+8{,}70$ p.p. | $+2$ / $-0$ | 0,5000 |
| **Controle — A.3 com $\ge 1$ reprovação (MMLU)** | 27 | 70,37% | **74,07%** | $+3{,}70$ p.p. (—) | 26 | 73,08% | **76,92%** | $+3{,}85$ p.p. | $+4$ / $-3$ | 1,0000 |
| **Controle — A.3 com $\ge 1$ reprovação (GPQA)** | 52 | 73,08% | 69,23% | $-3{,}85$ p.p. (—) | 45 | 71,11% | **80,00%** | $+8{,}89$ p.p. | $+8$ / $-4$ | 0,3880 |

[FIGURA 6: Desempenho condicional por área do conhecimento e por origem, prova e nível — corresponde a `analise/graficos_paper/02_areas_do_conhecimento.svg`, `03_comparacao_por_materia.svg` e `04_origem_nivel_e_complexidade.svg`]

Quatro padrões empíricos destacam-se nessa análise estratificada (observando-se que os valores-$p$ por subgrupo são exploratórios e sensíveis a correções de multiplicidade):

1. **Ganhos concentrados em problemas técnicos de alta complexidade e ciências exatas:** reunindo os estratos de maior densidade analítica (**GPQA Diamond + ITA + UNICAMP**, $N = 224$ sem falhas), o *harness* elevou a acurácia de $76{,}34\%$ para **$83{,}48\%$ ($\Delta = +7{,}14\text{ p.p.}$, $27$ resgates contra $11$ regressões, $p = 0{,}0139$)**. Por área do conhecimento (reagrupamento complementar sem falhas), **Exatas e tecnologia** registrou o maior benefício comparativo ($+3{,}76\text{ p.p.}$, saldo de $+14$ acertos em $372$ pares; $p$ nominal $= 0{,}0336$, $p$ ajustado de Holm $= 0{,}1342$), seguido por **Biológicas e saúde** ($+1{,}98\text{ p.p.}$, saldo $+2$ em $101$ pares), padrão convergente com o agrupamento original **STEM** ($+3{,}74\text{ p.p.}$, saldo $+16$ em $428$ pares, $p$ nominal $= 0{,}0226$, Holm $= 0{,}0905$). Nos subgrupos específicos em pares sem falha:
   - **ITA (Vestibulares):** avanço de $84{,}62\%$ para **$94{,}87\%$ ($+10{,}26\text{ p.p.}$, $+4/-0$, $n = 39$)**, atingindo $100\%$ em Física e Matemática do ITA e mantendo vantagem mesmo na avaliação completa ($+4{,}76\text{ p.p.}$, $83{,}33\%$ $\rightarrow$ $88{,}10\%$, $n = 42$).
   - **UNICAMP e Física (Vestibulares):** a UNICAMP alcançou $100{,}00\%$ ($+6{,}25\text{ p.p.}$, $n = 16$, sem falhas); Física nos Vestibulares avançou $+6{,}25\text{ p.p.}$ sem falhas ($n = 48$) e $+8{,}16\text{ p.p.}$ na avaliação completa ($n = 49$).
   - **GPQA Diamond:** ganho consistente nas três disciplinas sem falhas — Biologia passou de $61{,}11\%$ para $77{,}78\%$ ($+16{,}67\text{ p.p.}$, $+4/-1$, $n = 18$, amostra pequena com saldo de $+3$), Química de $61{,}64\%$ para $68{,}49\%$ ($+6{,}85\text{ p.p.}$, $+12/-7$, $n = 73$, maior ganho líquido por matéria com $+5$) e Física de $85{,}90\%$ para $89{,}74\%$ ($+3{,}85\text{ p.p.}$, $+6/-3$, $n = 78$). Na avaliação completa, porém, $12$ falhas operacionais em Química e $8$ em Física inverteram o saldo de ambas para $-4{,}71\text{ p.p.}$ e $-5{,}81\text{ p.p.}$, respectivamente.
2. **Perdas persistentes em humanas, ciências sociais e regimes próximos ao teto:** no conjunto **Geral/Teto (MMLU + ENEM + FUVEST)**, a abordagem orquestrada perdeu $-2{,}42\text{ p.p.}$ na avaliação completa ($p = 0{,}043$) e $-1{,}44\text{ p.p.}$ sem falhas ($+8/-15$). No **ENEM** ($n = 198$ sem falhas), a inferência direta já operava em $98{,}48\%$ (efeito teto): o *harness* não conseguiu nenhum resgate analítico válido, sofreu $1$ regressão semântica em Geografia ($-0{,}51\text{ p.p.}$) e acumulou $4$ falhas operacionais ($-1{,}97\text{ p.p.}$ na avaliação completa). Em **Humanas e sociais** (reagrupamento complementar sem falhas, $n = 228$), a perda foi de $-3{,}07\text{ p.p.}$ (saldo $-7$), com destaque para **Humanidades no MMLU** ($87{,}69\%$ $\rightarrow$ $80{,}00\%$, $-7{,}69\text{ p.p.}$, $+1/-6$, $n = 65$, sem nenhuma falha operacional). Nota-se ainda que, embora Humanas e sociais exiba acurácia final absoluta semelhante à de Exatas ($89{,}91\%$ contra $88{,}98\%$), o ganho comparativo sobre a inferência direta é claramente superior em Exatas.
3. **Crescimento monotônico do benefício conforme a demanda implícita da questão:** estratificando os $711$ pares sem falha em quartis de *tokens* da resposta da inferência direta (indicador independente da extensão do raciocínio demandado), o ganho do *harness* cresce monotonicamente de **$-0{,}6\text{ p.p.}$ no Q1** para **$+0{,}6\text{ p.p.}$ no Q2**, **$+1{,}7\text{ p.p.}$ no Q3** e **$+3{,}4\text{ p.p.}$ no Q4**. Nos tercis superiores por conjunto, o efeito acentua-se: nos Vestibulares ($> 691$ *tokens* na direta, $n = 86$), o ganho é de $+4{,}65\text{ p.p.}$ ($+4/-0$); no GPQA Diamond ($> 840$ *tokens*, $n = 56$), atinge **$+10{,}71\text{ p.p.}$ ($62{,}50\%$ $\rightarrow$ $73{,}21\%$, $+9/-3$)** — embora esse mesmo tercil concentre $12$ das $21$ falhas operacionais do GPQA. Em sentido oposto, nas questões mais curtas do MMLU ($\le 260$ *tokens*, $n = 95$), o *harness* regride $-3{,}16\text{ p.p.}$ ($+1/-4$).
4. **Comportamento polarizado dos verificadores internos (A.3 versus B.2):** intervenções da auditoria semântica de plano (A.3 com $\ge 1$ reprovação) associam-se a saldos positivos em todos os três conjuntos sem falhas ($+8{,}70\text{ p.p.}$ nos Vestibulares, $+3{,}85\text{ p.p.}$ no MMLU e $+8{,}89\text{ p.p.}$ no GPQA). Já a verificação local B.2 exibe uma bifurcação acentuada: quando todas as tarefas passam de primeira ($0$ reprovações), o *harness* supera a inferência direta em $+1{,}91\text{ p.p.}$ no agregado sem falhas e em **$+9{,}40\text{ p.p.}$ no GPQA Diamond ($75{,}17\%$ $\rightarrow$ $84{,}56\%$, $+21/-7$, $p = 0{,}0130$)**; com exatamente $1$ reprovação, o saldo se anula ($0{,}00\text{ p.p.}$, $+2/-2$); e a partir de **duas ou mais reprovações em B.2** ($28$ sessões), o desempenho colapsa para **$17{,}86\%$ na avaliação completa** ($16$ falhas operacionais) e **$41{,}67\%$ nas $12$ execuções válidas** (**$-33{,}33\text{ p.p.}$**, $0$ resgates contra $4$ regressões). De maneira correlata, no quartil de maior consumo de *tokens* do próprio *harness* na avaliação completa ($n = 184$), a acurácia cai $-7{,}6\text{ p.p.}$ ($79{,}3\%$ $\rightarrow$ $71{,}7\%$, $p = 0{,}034$), indicando que esforço excessivo na execução costuma sinalizar impasses, e não raciocínio produtivo.
