# Auditoria de Figuras, Diagramas, Tabelas e Gráficos

**Escopo de referência atualizado:**
- **Artigo resumido finalizado (régua de tom, abstração e terminologia):** `docs/paper/paper_resumido/Artigo_Resumido_INOVA_FEI.pdf` (e código TikZ da Figura 1 em `docs/paper/paper_resumido/main.tex`).
- **Diagrama conceitual completo atualizado:** `docs/paper/diagrams/ralph_loop_desenho.excalidraw` (atualizado no commit `48eac88`).
- **Gráficos experimentais prontos para publicação:** `analise/graficos_paper/01_resultado_global_e_benchmarks.{svg,png}` a `06_custo_e_ganho_de_acuracia.{svg,png}` (documentados em `analise/GRAFICOS_RESULTADOS_PAPER.md` e `analise/RELATORIO_DETALHADO_RESULTADOS_RALPH_LOOP.md`).
- **Auditoria técnica original:** `AUDITORIA_TCC.md`.

---

## Parte 1 — Mapeamento dos Elementos Visuais Existentes

### 1.1 Figuras e Tabelas do `TCC.tex` Original e Artefatos Atualizados

| Elemento | Arquivo de Origem / Referência | Seção no Paper | Status | Diagnóstico e Ações Recomendadas |
|---|---|---|---|---|
| **Logo institucional** | `docs/paper/logoinova.png` | Cabeçalho | `[MANTER]` | Artefato institucional obrigatório do template INOVA FEI. |
| **Figura 1 — *Ralph Wiggum Loop* original** | `docs/paper/diagrams/ralph_loop_original_png.png` | II. Referencial Bibliográfico | `[MANTER]` | Representa fielmente o paradigma original de Huntley. *(Ajuste cosmético opcional no `.excalidraw`: corrigir acento em "repositorio GIT" $\rightarrow$ "repositório Git".)* |
| **Figura 2 — Fluxo conceitual do *Ralph Wiggum Loop* adaptado** | `docs/paper/diagrams/ralph_loop_desenho.excalidraw` (diagrama atualizado no commit `48eac88`) e Figura 1 TikZ em `docs/paper/paper_resumido/main.tex` | III. Metodologia (`04_metodologia.md`) | `[REEXPORTAR / REFINAR RÓTULOS]` | O arquivo `.excalidraw` já foi atualizado para o fluxo em três macrofases (A.1–A.4, B.1–B.4, C.1–C.3), mas o PNG exportado (`ralph_loop_adaptado_png.png`) ainda é de agosto e precisa ser reexportado. **Recomendação de abstração acadêmica antes de exportar:** substituir no `.excalidraw` os rótulos com sintaxe de código (`depends_on`, `review`, `ResultsLedger`, `LearningsMemory`, `GlobalApproval`, `TECH`, `REV`) pelos equivalentes conceituais em português alinhados ao texto revisado e ao artigo resumido (*dependências lógicas*, *revisão*, *Livro de Resultados*, *Memória de Aprendizados*, *Registro Consolidado*, *validade técnica*, *verificação de revisão*). |
| **Tabela I — Cronograma das atividades** | `tab:cronograma` em `docs/paper/TCC.tex` | Pós-Seção IV (antigo) | `[REMOVER]` | Artefato de proposta/qualificação; substituído pelas Tabelas I a VII abaixo. |
| **8 SVGs legados não referenciados** | `docs/paper/diagrams/*.svg` | Nenhum | `[REMOVER]` | Esboços preliminares obsoletos da versão inicial do fluxo. |

---

## Parte 2 — Mapa Sincronizado de Figuras e Tabelas das Seções Revisadas

Todas as marcações abaixo estão sincronizadas com `04_metodologia.md` a `08_discussao_e_limitacoes.md`.

### 2.1 Figuras e Gráficos

| Marcação no Texto | Seção | Artefato Disponível / Ação | Conteúdo Exibido |
|---|---|---|---|
| `[FIGURA 1]` | II. Referencial Bibliográfico | `docs/paper/diagrams/ralph_loop_original_png.png` *(pronto)* | Fluxo original do *Ralph Wiggum Loop* na engenharia de software. |
| `[FIGURA 2]` | III. Metodologia (`04_metodologia.md`) | Reexportar de `docs/paper/diagrams/ralph_loop_desenho.excalidraw` (ou adaptar o TikZ limpo de `docs/paper/paper_resumido/main.tex` com numeração A.1–C.3 e repositórios de estado) | Macrofases A (Planejamento: A.1–A.4), B (Execução em Loop: B.1–B.4) e C (Criação da Resposta Final: C.1–C.3), reinicialização de contexto (*Fresh Context*), livro de resultados, memória transversal de aprendizados e encerramento *fail-closed*. |
| `[FIGURA 3]` | IV. Arquitetura e Decisões de Projeto (`05_implementacao_e_arquitetura.md`) | *[A criar — diagrama conceitual limpo em 2 painéis]* | **Painel (a):** Arquitetura em três camadas (domínio, coordenação *stateless* e integração/observabilidade), cadeia de validação estruturada em 3 níveis e mecanismos de contenção. **Painel (b):** Máquina de estados do livro de resultados (*vigente* $\rightarrow$ *substituído* / *aguardando revalidação*) sincronizada à memória transversal de aprendizados (retirada/restauração preservando notas do enunciado). |
| `[FIGURA 4]` | VI. Resultados — Seção VI.B (`07_resultados.md`) | **Pronto:** `analise/graficos_paper/01_resultado_global_e_benchmarks.{svg,png}` | Diferença pareada de acurácia ($\Delta$ em p.p.) no agregado global e nos três benchmarks (GPQA Diamond, MMLU e Vestibulares), comparando avaliação completa ($N = 743$) e pares sem falha ($N = 711$). |
| `[FIGURA 5]` | VI. Resultados — Seção VI.C (`07_resultados.md`) | **Pronto:** `analise/graficos_paper/06_custo_e_ganho_de_acuracia.{svg,png}` *(opcionalmente acompanhado de painel de barras horizontais de consumo por etapa A.1–C.3)* | Relação entre multiplicador de *tokens* e diferença de acurácia nos pares sem falha (com IC 95% aproximado), evidenciando $98{,}4\times$ global, $140{,}8\times$ no MMLU ($-2{,}13$ p.p.), $99{,}1\times$ no GPQA ($+6{,}51$ p.p.) e $76{,}9\times$ nos Vestibulares ($+1{,}54$ p.p.). |
| `[FIGURA 6]` | VI. Resultados — Seção VI.D (`07_resultados.md`) | **Prontos:** `analise/graficos_paper/02_areas_do_conhecimento.{svg,png}`, `03_comparacao_por_materia.{svg,png}` e `04_origem_nivel_e_complexidade.{svg,png}` *(selecionar 2 ou compor multipainel conforme espaço no LaTeX)* | Desempenho condicional com e sem falhas por área do conhecimento (Exatas e tecnologia $+3{,}76$ p.p., Biológicas e saúde $+1{,}98$ p.p., Humanas e sociais $-3{,}07$ p.p.), matérias com $\ge 18$ pares e origem/nível (ITA $+10{,}26$ p.p., GPQA $+6{,}51$ p.p., UNICAMP $+6{,}25$ p.p., ENEM $-0{,}51$ p.p.). |
| `[FIGURA 7]` | VII. Discussão e Causa Raiz (`08_discussao_e_limitacoes.md`) | **Pronto:** `analise/graficos_paper/05_erros_e_causas_das_falhas.{svg,png}` | Painel (A): resultados não corretos nos 743 pares (alternativa errada válida vs. falha operacional: 89+2 na direta contra 75+31 na orquestrada). Painel (B): causa terminal das 31 falhas do *harness* (16 cinco tentativas de tarefa, 8 JSON/contrato, 3 tempo de sessão, 2 resposta final inválida, 1 cinco planos reprovados, 1 crédito do provedor). |

### 2.2 Tabelas

| Marcação no Texto | Seção | Conteúdo Estruturado |
|---|---|---|
| `[TABELA I]` | IV. Arquitetura e Decisões de Projeto (`05_implementacao_e_arquitetura.md`) | Mecanismos de contenção operacional, limites de orçamento, política dinâmica de temperatura e encerramento *fail-closed* (sem nomes de variáveis de código). |
| `[TABELA II]` | V. Metodologia de Avaliação (`06_metodologia_de_avaliacao.md`) | Especificação dos três conjuntos avaliados (Vestibulares brasileiros, MMLU e GPQA Diamond), proveniência, protocolo *zero-shot*, amostragem e cobertura pareada ($268/270$, $285/285$, $190/198$). |
| `[TABELA III]` | VI. Resultados — Seção VI.B (`07_resultados.md`) | Acurácia pareada na avaliação completa ($N = 743$) versus pares sem falha ($N = 711$), com IC 95% de Wilson, $\Delta$, falhas, resgates/regressões e $p$-valor exato de McNemar. |
| `[TABELA IV]` | VI. Resultados — Seção VI.C (`07_resultados.md`) | Consumo de *tokens* (média, DP, mediana, IQR, razão), latência e chamadas ao modelo por conjunto avaliado. |
| `[TABELA V]` | VI. Resultados — Seção VI.C (`07_resultados.md`) | Distribuição agregada de chamadas e *tokens* (entrada/saída) pelas dez etapas do *harness* (A.1 a C.3). |
| `[TABELA VI]` | VI. Resultados — Seção VI.D (`07_resultados.md`) | Desempenho condicional por regime de complexidade, área do conhecimento (reagrupamento complementar e agrupamento original STEM), quartis de *tokens* da inferência direta e variáveis internas de controle (A.3 e B.2). |
| `[TABELA VII]` | VII. Discussão e Limitações (`08_discussao_e_limitacoes.md`) | Mapeamento entre os seis padrões empíricos de erro/falha e as hipóteses técnicas de melhoria (H1 a H6). |
