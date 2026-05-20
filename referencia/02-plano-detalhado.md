# Plano detalhado dos módulos — Claude Design

Conteúdo expandido dos oito módulos de aprendizado. Cada módulo traz objetivo, conteúdo a estudar, atividades práticas, entregável e critério de avanço. O índice resumido fica no `CLAUDE.md` na raiz do projeto.

Recomenda-se concluir o entregável antes de avançar, pois ele alimenta o módulo seguinte.

---

## Módulo 1 — Fundamentos e primeira exposição

**Objetivo:** construir base documental estruturada sobre a ferramenta e executar a primeira geração a partir de conhecimento consolidado, não por tentativa exploratória.

O módulo divide-se em duas fases sequenciais e obrigatórias. A Fase 1 é pré-requisito da Fase 2: nenhuma geração deve ocorrer antes que o mapeamento da ferramenta esteja concluído e registrado. O entregável final combina os artefatos de documentação produzidos na Fase 1 com a primeira peça gerada na Fase 2 — um conjunto que serve de insumo direto para os Módulos 2 e 3.

---

### Fase 1 — Reconhecimento e documentação

**Objetivo da fase:** mapear exaustivamente a ferramenta — fontes oficiais, interface, modos de criação, terminologia — e consolidar esse conhecimento em artefatos de referência duráveis, reutilizáveis em todos os módulos subsequentes. Nenhuma ação na ferramenta ocorre nesta fase além de navegação passiva.

#### Teoria associada

Fundamentos de percepção e interface que orientam a exploração da Fase 1, em [04-teoria-design.md](04-teoria-design.md):

- [1.1 Manipulação direta (Shneiderman)](04-teoria-design.md#11-manipulação-direta-shneiderman) — dicotomia chat (macro instructions) vs. canvas (direct manipulation) como critério de seleção de modo de edição.
- [1.2 Affordances e signifiers (Norman)](04-teoria-design.md#12-affordances-e-signifiers-norman) — protocolo de mapeamento deliberado de signifiers durante exploração passiva da interface.

---

#### Conteúdo a estudar

As 8 fontes oficiais da Anthropic, catalogadas em [Seção 8 — Fontes consultadas](01-sintese-claude-design.md#8-fontes-consultadas). Ordem de leitura recomendada: artigo de lançamento → vídeo oficial → artigos de suporte (Get started, Design system, Admin guide, Pricing) → tutoriais (Prototypes and UX, Presentations and Slide Decks).

#### Atividades da Fase 1

1. Ler todas as fontes oficiais na ordem acima. Registrar em [01-sintese-claude-design.md](01-sintese-claude-design.md) qualquer informação que não esteja ainda documentada.
2. Acessar `claude.ai/design` sem criar projeto. Percorrer os quatro cards do painel de criação (Prototype, Slide Deck, From Template, Other), selecionar cada um e mapear campos e opções disponíveis. Confrontar com a descrição em [Seção 2 — Painel de criação de projetos](03-interface-e-funcionalidades.md#2-painel-de-criação-de-projetos).
3. Verificar terminologia: garantir que os glossários em ambos os arquivos de referência cobrem todos os termos encontrados durante a leitura. Adicionar entradas ausentes.
4. Verificar disponibilidade do plano contratado e confirmar acesso a `claude.ai/design`.

#### Entregáveis da Fase 1

- [01-sintese-claude-design.md](01-sintese-claude-design.md) — referência estratégica completa: identificação, capacidades, acesso, limites, posicionamento, fontes, glossário de termos de design.
- [03-interface-e-funcionalidades.md](03-interface-e-funcionalidades.md) — referência operacional completa: modos de criação, mecânica do canvas, inputs, exportação, handoff, glossário de termos técnicos de interface.

---

### Fase 2 — Primeira geração informada

**Objetivo da fase:** executar a primeira geração da ferramenta com prompt estruturado, aplicando o conhecimento consolidado na Fase 1. O resultado desta fase é a matéria-prima sobre a qual os Módulos 2 e 3 constroem — não é descartável.

#### Conteúdo a estudar

Estrutura de prompt eficaz: os quatro elementos — **goal, layout, content, audience** — conforme documentados na seção "Write effective prompts" do artigo [Get started with Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design). O Módulo 2 aprofundará esse framework; aqui basta aplicá-lo de forma consciente para que o entregável seja suficientemente qualificado para servir de base de comparação no módulo seguinte.

#### Atividades da Fase 2

1. Escolher o objeto da primeira geração: um projeto real ou fictício de interesse genuíno, pois este projeto acompanhará os Módulos 2 e 3. Critério: deve ser algo concreto o suficiente para ter audiência definível e conteúdo real.
2. Redigir o prompt fora da ferramenta, nos quatro elementos, antes de abrir qualquer projeto. O prompt escrito antecipadamente obriga decisões explícitas em vez de improvisação incremental.
3. Criar o projeto no modo adequado ao objeto: Prototype (High Fidelity) para interface de produto; Slide Deck para apresentação; Other para landing page ou one-pager.
4. Executar a geração. Não iterar neste momento — o objetivo é registrar o que o prompt estruturado produz em uma única passagem.
5. Registrar: o prompt completo com os quatro elementos identificados, o modo de criação escolhido e a justificativa, e três observações de avaliação (o que funcionou / o que não funcionou / o que seria diferente com mais contexto de marca).
6. Salvar os registros em `01-fundamentos/notas-primeira-geracao.md` e o export da peça em `01-fundamentos/`.

#### Entregável do Módulo 1

**Parte A** (Fase 1): arquivos de referência concluídos — [01-sintese-claude-design.md](01-sintese-claude-design.md) e [03-interface-e-funcionalidades.md](03-interface-e-funcionalidades.md).

**Parte B** (Fase 2): primeira peça gerada (export ou screenshot), acompanhada do arquivo `01-fundamentos/notas-primeira-geracao.md` contendo o prompt utilizado (com os quatro elementos nomeados) e as três observações de avaliação.

As observações da Parte B são o insumo direto do Módulo 2: o mesmo prompt será reescrito com o framework completo e a mesma peça será regenerada para comparação estruturada antes/depois.

**Critério de avanço:** os dois arquivos de referência estão completos e refletem a ferramenta como observada; a peça está salva em `01-fundamentos/`; o arquivo de notas contém prompt e observações registrados por escrito.

---

## Módulo 2 — Prompt engineering visual

**Objetivo:** produzir primeiros rascunhos consistentemente úteis ao escrever prompts estruturados.

**Conteúdo a estudar:**
- A regra dos quatro elementos do prompt eficaz: **goal, layout, content, audience**.
- Comparação entre prompt fraco e prompt forte.
- Cinco padrões de prompt que funcionam bem (investor one-pager, landing wireframe, board slide, app screen, marketing variant).

**Atividades práticas:**
- Pegar o entregável do Módulo 1 e regenerá-lo com um prompt detalhado seguindo os quatro elementos.
- Reescrever três prompts vagos ("faça um deck", "design um app") em versões fortes.

**Entregável 2:** landing page do Módulo 1 reescrita com prompt completo, com diferença visível em qualidade documentada (antes/depois e o que mudou no prompt).

**Critério de avanço:** escreve prompts que produzem rascunhos utilizáveis sem mais de uma rodada de correção grosseira.

### Teoria associada

Domínio 1 (Percepção e linguagem visual) de [04-teoria-design.md](04-teoria-design.md):

- [1.3 Vocabulário descritivo de propriedades visuais](04-teoria-design.md#13-vocabulário-descritivo-de-propriedades-visuais) — nomenclatura precisa de atributos como *contrast*, *density*, *rhythm* e *optical alignment* como handles acionáveis em prompt.
- [1.4 Princípios da Gestalt aplicados a UI](04-teoria-design.md#14-princípios-da-gestalt-aplicados-a-ui) — *proximity*, *similarity*, *figure-ground* como instrumento de diagnóstico e instrução de layout.
- [1.5 Data-ink ratio e densidade informacional (Tufte)](04-teoria-design.md#15-data-ink-ratio-e-densidade-informacional-tufte) — eliminação de chartjunk em dashboards e slides com dados.

---

## Módulo 3 — Domínio do ciclo de iteração

**Objetivo:** saber quando usar chat, comentários inline, edição direta e sliders, otimizando para velocidade.

**Conteúdo a estudar:**
- Quando usar chat (mudanças amplas, estruturais, estéticas).
- Quando usar inline comment (alterações em um único elemento já selecionado).
- Quando usar edição direta de texto (correções de copy sem custo de IA).
- Quando usar sliders (micro-ajustes de spacing, color, layout).
- Padrão de "aplicar mudança no design todo" via chat após ajuste local.

**Atividades práticas:**
- Refinar o entregável do Módulo 2 fazendo dez alterações distintas, uma com cada modo, registrando qual foi mais rápido.
- Testar o workaround para comentários sumirem (colar no chat).

**Entregável 3:** versão refinada da landing com um log curto (Markdown) mapeando dez decisões de edição ao modo escolhido e o motivo.

**Critério de avanço:** identifica em três segundos qual modo de edição aplicar para uma demanda dada.

### Teoria associada

Domínio 2 (Crítica, iteração e referências) de [04-teoria-design.md](04-teoria-design.md):

- [2.1 Crítica de design como prática estruturada](04-teoria-design.md#21-crítica-de-design-como-prática-estruturada) — ancoragem no objetivo antes de cada instrução de iteração (Connor & Irizarry).
- [2.2 Framework DIE — Describe / Interpret / Evaluate](04-teoria-design.md#22-framework-die--describe--interpret--evaluate) — protocolo de prompt que separa diagnóstico de solução.
- [2.3 Specificity em feedback](04-teoria-design.md#23-specificity-em-feedback) — feedback específico transfere a decisão de design para o praticante.

---

## Módulo 4 — Inputs avançados (referências e codebase)

**Objetivo:** explorar todos os tipos de entrada que enriquecem o contexto do Claude.

**Conteúdo a estudar:**
- Upload de imagens (screenshot de concorrente, moodboard, sketch).
- Upload de DOCX/PPTX/XLSX (briefs, decks antigos, planilhas de dados).
- Link de repositório GitHub ou zip.
- Web capture (extração de tokens visuais de site público).
- Limites de tamanho (zip até ~500 MB; remover `node_modules` antes).

**Atividades práticas:**
- Subir um screenshot de uma landing que admira e pedir "match this structure but for my product".
- Subir uma planilha (CSV/XLSX) com dados e pedir um slide com gráfico fiel.
- Usar web capture em um site cujo estilo gostaria de emprestar.
- Apontar para um repositório próprio (mesmo simples) e observar o que é extraído.

**Entregável 4:** um pitch deck de 8 slides para um produto fictício/autoral, gerado combinando: brief em DOCX + planilha de dados em XLSX + web capture de um site referência.

**Critério de avanço:** sabe escolher e combinar inputs de modo a reduzir explicitação textual no prompt.

### Teoria associada

Domínios 1 e 2 de [04-teoria-design.md](04-teoria-design.md):

- [1.6 Visual literacy aplicada a referências](04-teoria-design.md#16-visual-literacy-aplicada-a-referências) — decomposição de referências em atributos discretos antes do upload; prevenção de cargo culting.
- [2.4 Moodboard com intencionalidade (Munari)](04-teoria-design.md#24-moodboard-com-intencionalidade-munari) — seleção intencional ancorada em pergunta específica vs. acúmulo genérico de imagens.
- [2.5 Audit competitivo como input estruturado](04-teoria-design.md#25-audit-competitivo-como-input-estruturado) — tabelamento de dimensões fixas (Nielsen Norman) como contexto mais eficaz do que descrições prosadas.

---

## Módulo 5 — Design system organizacional (setup central da ferramenta)

**Contexto e importância.** Este é o módulo mais relevante da trilha, porque o design system é a única configuração da ferramenta que **compõe ao longo do tempo**: é one-time setup no nível da organização e passa a ser aplicado automaticamente a todos os projetos criados posteriormente. Sem ele, a saída tende a ser "funcional, mas genérica". Com ele, cada novo projeto herda paleta, tipografia, componentes e padrões de layout sem necessidade de re-explicitar marca em cada prompt.

**Objetivo:** construir, publicar e iterar um design system organizacional próprio, atingindo o estado em que prompts deixam de mencionar identidade visual e mesmo assim produzem saídas on-brand.

### Setup oficial em 4 passos (fonte: help center)

**Pré-requisitos.** Permissões de admin da organização para setup, e pelo menos uma das seguintes fontes de material:

- Codebase com design system ou biblioteca de componentes.
- Slide deck ou documento que reflita a identidade visual.
- Brand guideline assets (logos, paletas, especificações tipográficas).

**Passo 1 — Criar ou alternar para sua organização.** Em `claude.ai/design`, no canto inferior esquerdo do project picker, clicar no nome da organização ativa. Selecionar a organização desejada ou criar uma nova. O fluxo de onboarding inicia automaticamente.

**Passo 2 — Subir assets de marca e produto.** Durante o onboarding (ou depois, via Organization Settings), enviar os materiais. Tipos suportados:

- **Codebases** — upload de zip ou link de repositório (exemplo: biblioteca de componentes React). Claude lê componentes e estilos. Resultado tende a ser melhor quando o repositório usa tokens declarados (Tailwind config, CSS variables, bibliotecas como shadcn).
- **Prototypes** — screenshots, fluxos web, arquivos de design existentes.
- **Slide decks ou documentos** — mesmo um PowerPoint ou PDF bem desenhado serve; Claude extrai cores, padrões de layout e escolhas tipográficas.
- **Individual assets** — logos, arquivos de paleta, especimens tipográficos.

Apenas uma fonte é suficiente para começar; múltiplas fontes dão mais material para análise e refinam a extração.

**Passo 3 — Revisar o sistema gerado.** O sistema (UI kit) gerado tipicamente cobre:

- **Color palette** — primária, secundária, accent.
- **Typography** — famílias, tamanhos, pesos.
- **Components** — buttons, cards, navigation e outros padrões reutilizáveis.
- **Layout patterns** — spacing, grid, estruturas de página.

Validação recomendada: criar um projeto-teste e usar prompts deliberadamente genéricos para ver o que o sistema impõe sem direcionamento explícito. Exemplos sugeridos pela documentação:

- "Create a landing page for [seu produto]."
- "Design a dashboard showing [métricas relevantes]."
- "Make a presentation about [tópico recorrente do seu time]."

Se o resultado não casar com a expectativa de marca, voltar ao Passo 2 com assets adicionais ou diferentes.

**Passo 4 — Publicar.** Ativar o toggle "Published". A partir desse momento, qualquer projeto novo criado a partir do homescreen do Claude Design (estando na organização correspondente) usa esse sistema em vez do default.

### Recomendações oficiais para qualidade do sistema

- **Incluir exemplos finalizados, não só specs.** Uma landing page ou marketing site finalizado comunica mais sobre a sensação da marca do que uma paleta isolada. O Claude lê estilo emergente, não só tokens.
- **Iterar.** Primeira extração raramente captura a marca por completo. Subir assets adicionais ou diferentes melhora resultado.

### Atualizando o sistema (Remix)

Marcas evoluem. Em Organization Settings, clicar em "Open" ao lado do design system desejado, depois no botão "Remix" no canto superior direito. Isso abre uma interface de chat à esquerda na qual é possível instruir o Claude a alterar paleta, componentes, padrões ou qualquer outro aspecto via linguagem natural.

### Múltiplos sistemas

Suportado: a organização pode manter mais de um sistema simultaneamente (útil para sub-marcas, produtos distintos ou linhas de comunicação separadas). Em cada criação de projeto, escolhe-se qual sistema aplicar.

### Atividades práticas

- Definir uma marca pessoal (do Marcel ou de um projeto autoral) com paleta, fontes e logo.
- Reunir pelo menos duas fontes de material para o setup — recomendado: (a) repositório com Tailwind/CSS variables, (b) uma peça finalizada (landing real ou bem desenhada) que represente a marca.
- Executar os quatro passos oficiais e publicar o sistema.
- Rodar os três prompts de validação genéricos e julgar o resultado contra expectativa de marca.
- Iterar via Remix com pelo menos uma instrução de alteração (ex.: ajustar contraste da cor secundária, trocar a fonte de display).
- Criar uma peça nova **sem mencionar paleta, tipografia ou componentes no prompt**, apenas o conteúdo desejado, para validar a herança automática.

### Entregável 5

Um design system publicado, com registro do processo (assets de origem, três validações iniciais, alteração via Remix) e uma peça final (landing, deck ou one-pager) que comprova herança automática de identidade visual sem mencionar marca no prompt.

### Critério de avanço

Entende a relação entre qualidade dos inputs do sistema e qualidade das saídas; sabe usar Remix para evoluir o sistema; é capaz de planejar quando convém criar um sistema adicional em vez de modificar o existente.

### Teoria associada

Domínio 3 (Sistemas de design) de [04-teoria-design.md](04-teoria-design.md):

- [3.1 Atomic Design (Brad Frost)](04-teoria-design.md#31-atomic-design-brad-frost) — taxonomia atoms/molecules/organisms/templates/pages para organização de assets antes do upload.
- [3.2 Semântica de design tokens](04-teoria-design.md#32-semântica-de-design-tokens) — camadas primitive/semantic/component; verificação de estratificação antes de submeter codebase.
- [3.3 Sistema versus biblioteca](04-teoria-design.md#33-sistema-versus-biblioteca) — o Claude extrai a biblioteca automaticamente; a camada de sistema (princípios, governança) permanece responsabilidade humana.
- [3.4 Sub-marca: quando criar sistema novo vs. variante (Neumeier)](04-teoria-design.md#34-sub-marca-quando-criar-sistema-novo-vs-variante-neumeier) — critério de decisão para fragmentação ou consolidação de sistemas.

---

## Módulo 6 — Workflows reais por caso de uso

**Objetivo:** dominar os seis principais formatos de entrega ao final do qual o aprendiz tem peças prontas para portfólio.

**Conteúdo a estudar:**
- Particularidades de cada caso de uso (prototype, wireframe, exploration, deck, marketing, frontier).
- Quando exportar para qual formato (PDF, PPTX, Canva, HTML standalone).
- Limitações específicas: PPTX pode perder fontes customizadas; PDF preserva links de protótipo; HTML standalone roda em qualquer navegador.

**Atividades práticas (uma peça por subtipo, todas dentro do design system do Módulo 5):**
1. Protótipo interativo de um fluxo de onboarding mobile (5 telas).
2. Wireframe de produto SaaS (3 telas principais).
3. Exploração: gerar 3 direções estéticas distintas para a mesma landing.
4. Pitch deck de 10 slides para um produto autoral, exportado em PPTX.
5. Peça de marketing: landing + post LinkedIn + story Instagram, todos coerentes.
6. Frontier design: experimento com um elemento interativo de fronteira (canvas com shader simples, áudio reativo ou objeto 3D).

**Entregável 6:** seis peças finalizadas e organizadas em uma pasta de portfólio.

**Critério de avanço:** sabe escolher o formato de saída e exportação adequados a cada cenário profissional.

### Teoria associada

Domínio 4 (Formatos de entrega) de [04-teoria-design.md](04-teoria-design.md), organizado por entregável:

- [4.1 Microinteractions (Dan Saffer)](04-teoria-design.md#41-microinteractions-dan-saffer--protótipos) — trigger/rules/feedback/loops como estrutura de prompt para protótipos interativos.
- [4.2 Information Architecture (Rosenfeld, Morville, Arango)](04-teoria-design.md#42-information-architecture--wireframes-rosenfeld-morville-arango) — quatro sistemas (organização, rotulagem, navegação, busca) como pré-decisão antes de gerar wireframe.
- [4.3 Divergent thinking (IDEO)](04-teoria-design.md#43-divergent-thinking-ideo--exploração-de-direções) — instrução de variação sem otimização para liberar o modelo do centro estatístico.
- [4.4 Presentation Zen (Garr Reynolds)](04-teoria-design.md#44-presentation-zen-e-narrativa-visual-garr-reynolds--pitch-decks) — contrato de uma ideia por slide, texto mínimo, arco narrativo.
- [4.5 Retórica visual e modelo AIDA (Weinschenk)](04-teoria-design.md#45-retórica-visual-e-modelo-aida-weinschenk--marketing-collateral) — sequência Attention/Interest/Desire/Action como estrutura de prompt para landing pages.
- [4.6 12 Princípios de animação e Material Motion](04-teoria-design.md#46-12-princípios-de-animação-e-material-motion--frontier-design) — vocabulary canônico de animação (Disney/Material) para frontier design.

---

## Módulo 7 — Handoff para Claude Code

**Objetivo:** transformar um design em código real implementado, fechando o ciclo idea → prototype → code.

**Conteúdo a estudar:**
- Diferença entre Claude Design e Claude Code.
- Mecânica do handoff: bundle estruturado, instrução única em terminal.
- Aderência ao framework existente (React, Next.js, Vue, etc.) e ao layout de arquivos do repositório.

**Atividades práticas:**
- Configurar Claude Code no editor de preferência (VS Code costuma ser o caminho mais direto).
- Pegar o protótipo do Módulo 6 (item 1 ou 2) e fazer o handoff completo.
- Revisar o diff gerado, ajustar manualmente onde necessário e medir quanto do design foi preservado.

**Entregável 7:** repositório (público ou privado) com o protótipo implementado a partir do handoff, com README descrevendo decisões e ajustes.

**Critério de avanço:** consegue articular profissionalmente o fluxo design-to-code usando Claude Design + Claude Code como vantagem competitiva.

### Teoria associada

Domínios 2, 3 e 5 de [04-teoria-design.md](04-teoria-design.md):

- [5.1 Frontend Design como disciplina intermediária (Brad Frost)](04-teoria-design.md#51-frontend-design-como-disciplina-intermediária-brad-frost) — checklist de estados, edge cases e acessibilidade antes de aceitar o diff.
- [5.2 A evolução histórica de specs e handoff](04-teoria-design.md#52-a-evolução-histórica-de-specs-e-handoff) — Zeplin → Figma Dev Mode → IA→IA; concentração do controle de qualidade humano.
- [3.5 Design tokens como contrato design-engenharia](04-teoria-design.md#35-design-tokens-como-contrato-design-engenharia) — handoff eficiente como consequência direta da qualidade do design system do Módulo 5.
- [2.6 Pixel-perfect vs. design intent (Cap Watkins)](04-teoria-design.md#26-pixel-perfect-vs-design-intent-cap-watkins) — escala de prioridade para revisão de diff: diferenças de intent são bloqueadoras, diferenças cosméticas raramente são.

---

## Módulo 8 — Governança, limites e maturidade profissional

**Objetivo:** estar pronto para defender o uso da ferramenta em contexto profissional (clientes, equipe, empresa), entendendo riscos e workarounds.

**Conteúdo a estudar:**
- Lista oficial de limitações conhecidas e workarounds.
- Restrições de governança (sem audit log, sem residência de dados, persistência de uploads).
- Política de sharing organizacional e suas implicações para envio a clientes externos (exportar PDF/HTML).
- Quando Claude Design **não** é a ferramenta correta: UI de produção consumer-grade pixel-precise, design system de escala enterprise complexo, trabalho dependente de biblioteca de imagens stock.
- Onde a ferramenta encaixa em workflows com Figma e Canva.

**Atividades práticas:**
- Redigir um documento curto de "quando indicar Claude Design para um cliente" (uma página).
- Listar três cenários reais em que o usuário recomendaria Figma ou Canva no lugar.
- Documentar três workarounds que já aplicou nos módulos anteriores.

**Entregável 8:** guia executivo de uma página, em PDF, sobre uso profissional do Claude Design — utilizável como peça de portfólio e como material de venda.

**Critério de avanço:** consegue conversar com clareza sobre fit, custo, risco e payoff da ferramenta com qualquer interlocutor (técnico, designer ou de negócios).

### Teoria associada

Domínio 6 (Prática profissional e governança) de [04-teoria-design.md](04-teoria-design.md):

- [6.1 Ética de design e responsabilidade do praticante (Monteiro)](04-teoria-design.md#61-ética-de-design-e-responsabilidade-do-praticante-monteiro) — três perguntas de triagem antes de aceitar trabalho com IA generativa.
- [6.2 Inclusive Design (Microsoft; Kat Holmes)](04-teoria-design.md#62-inclusive-design-microsoft-kat-holmes) — três princípios; desvios explícitos dos defaults da ferramenta como prática profissional.
- [6.3 WCAG como piso, não teto](04-teoria-design.md#63-wcag-como-piso-não-teto) — explicitação do nível de acessibilidade entregue a clientes; proteção jurídica.
- [6.4 O risco estético do "AI-generated look"](04-teoria-design.md#64-o-risco-estético-do-ai-generated-look) — padrão visual genérico como sinal negativo; antídoto via especificidade (Módulos 3, 4, 5).
- [6.5 Design sustentável (Tim Frick)](04-teoria-design.md#65-design-sustentável-tim-frick) — custo de inferência como variável de decisão ética e argumento profissional.

---

## Projeto integrador (opcional, após Módulo 8)

Conceber e entregar **um produto autoral mínimo viável** — site institucional + um aplicativo simples — usando exclusivamente o stack:

1. Conceito e estratégia no Claude Design.
2. Design system publicado.
3. Telas e protótipo no Claude Design.
4. Handoff para Claude Code.
5. Polimento manual no editor.
6. Deploy.

Esse projeto serve simultaneamente para portfólio, para produto próprio e para consolidar fluência.
