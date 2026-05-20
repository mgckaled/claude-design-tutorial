# Teoria de design — referência transversal

Documento de referência para os fundamentos teóricos que embasam o plano de aprendizado. Organizado por domínio temático, não por sequência de módulos, para permitir consulta não-linear e leitura por afinidade conceitual.

Para localizar a teoria vinculada a um módulo específico, consultar a seção "Teoria associada" em cada módulo de [02-plano-detalhado.md](02-plano-detalhado.md). As referências cruzadas neste documento indicam onde cada conceito é aplicado na prática.

---

## 1. Percepção e linguagem visual

### 1.1 Manipulação direta (Shneiderman)

Ben Shneiderman cunhou o conceito de *direct manipulation* (1983) para descrever interfaces nas quais o objeto de interesse é representado visualmente e as ações ocorrem por gestos sobre ele, com feedback imediato e reversível. Claude Design hibridiza esse paradigma com instrução linguística: o canvas oferece manipulação direta para mudanças localizadas; o chat oferece o que Shneiderman denomina *macro instructions* para mudanças estruturais. Reconhecer essa distinção antes de usar a ferramenta permite antecipar qual modo de edição aplicar em cada situação, em vez de tratar a escolha como preferência pessoal. A dicotomia está diretamente mapeada na [Seção 4 de 03-interface-e-funcionalidades.md](03-interface-e-funcionalidades.md).

**Aplicado em:** Módulo 1, Fase 1 (orientação de exploração da interface); Módulo 3 (critério de seleção do modo de edição).

### 1.2 Affordances e signifiers (Norman)

Don Norman distingue *affordance* (o que um objeto permite que se faça com ele) de *signifier* (a pista perceptual de que essa ação existe). A distinção tem valor operacional imediato: ao explorar uma interface desconhecida, mapear os signifiers visíveis — cursores que mudam, barras flutuantes que aparecem ao selecionar, texto que se torna editável ao clicar — é o protocolo mais eficiente para construir fluência operacional sem tentativa e erro. No Claude Design, os signifiers do canvas estão sistematizados em [03-interface-e-funcionalidades.md, Seção 3](03-interface-e-funcionalidades.md).

**Aplicado em:** Módulo 1, Fase 1 (protocolo de mapeamento da interface).

### 1.3 Vocabulário descritivo de propriedades visuais

A qualidade de um prompt visual depende menos de eloquência e mais da capacidade de nomear atributos discretos com precisão. As categorias mais operacionalmente úteis são: *contrast* (diferença de tamanho, peso, cor ou posição entre elementos), *weight* (peso tipográfico e peso visual percebido), *density* (razão entre informação e espaço disponível, signal-to-noise), *rhythm* (cadência repetitiva ou deliberadamente variada de elementos), *negative space* (espaço intencional versus espaço residual) e *optical alignment* (alinhamento percebido pelo olho versus alinhamento matemático). Cada termo opera como um *handle* que o Claude Design reconhece e ao qual responde com uma mudança específica. A instrução "aumente o contraste hierárquico entre H1 e H2 via peso tipográfico, não via tamanho" produz resultado diferente — e mais previsível — do que "deixe mais legível".

**Aplicado em:** Módulo 2 (escrita de prompts estruturados); Módulo 3 (feedback específico em iteração).

### 1.4 Princípios da Gestalt aplicados a UI

Os princípios clássicos da Gestalt — *proximity*, *similarity*, *closure*, *continuity*, *common region*, *figure-ground* — descrevem como o sistema visual humano agrupa elementos antes que a cognição consciente entre em ação. Em prompt, esses princípios se traduzem em instruções de organização diretamente aplicáveis: "agrupe os filtros por proximidade, sem borda visível"; "use figure-ground reversal no CTA primário para maximizar saliência". Como protocolo diagnóstico, são ainda mais valiosos: quando um layout "parece confuso" sem causa aparente, a causa quase sempre é violação de *proximity* ou *common region* identificável com precisão.

**Aplicado em:** Módulo 2 (estruturação de prompts de layout); Módulo 3 (diagnóstico durante ciclo de iteração).

### 1.5 Data-ink ratio e densidade informacional (Tufte)

Edward Tufte propõe maximizar a proporção entre tinta que carrega dado e tinta total — princípio especialmente relevante quando o Claude Design, sem instrução contrária, tende a gerar dashboards visualmente decorados. Prompts informados por Tufte ("remova chartjunk; use grid lines de no máximo 10% de opacidade; eixos sem caixa; sem gradientes em áreas de dado") elevam consistentemente o teto de qualidade para slides com dados e visualizações. O conceito de *chartjunk* — elementos decorativos que não carregam informação — é o mais imediatamente acionável em prompts de geração de gráficos.

**Aplicado em:** Módulo 2 (prompts de dashboards e slides com dados); Módulo 6, entrega 4 (pitch deck com dados).

### 1.6 Visual literacy aplicada a referências

A diferença entre quem usa referências de forma produtiva e quem acumula imagens sem propósito é a capacidade de decompor uma referência em atributos discretos: paleta dominante, contraste tipográfico, densidade informacional, padrão de grid, vocabulário fotográfico, tratamento de bordas, escala de espaçamento. Ao subir uma referência ao Claude Design, é significativamente mais eficaz acompanhá-la com um diagnóstico explícito ("dessa landing me interessa apenas a hierarquia tipográfica do hero e o tratamento de bordas dos cards; ignorar paleta e fotografia") do que confiar que o modelo identificará sozinho o que importa. Sem direcionamento, a IA tende ao *cargo culting* — replica superficialmente sem absorver a lógica subjacente.

**Aplicado em:** Módulo 4 (uso de screenshots e referências como input).

**Bibliografia da seção:**
- Ben Shneiderman, *Direct Manipulation: A Step Beyond Programming Languages* (IEEE Computer, 1983).
- Don Norman, *The Design of Everyday Things* (rev. ed. 2013), cap. 1.
- Ellen Lupton, *Thinking with Type* (2nd ed., 2010).
- Adam Wathan & Steve Schoger, *Refactoring UI* (2018). https://www.refactoringui.com
- Donald Hoffman, *Visual Intelligence* (2000).
- Edward Tufte, *The Visual Display of Quantitative Information* (2nd ed., 2001).
- Interaction Design Foundation, verbete *Gestalt Principles*. https://www.interaction-design.org/literature/topics/gestalt-principles

---

## 2. Crítica, iteração e referências

### 2.1 Crítica de design como prática estruturada

Adam Connor e Aaron Irizarry argumentam, em *Discussing Design*, que crítica não é opinião — é um método estruturado para separar reação subjetiva ("não gostei") de avaliação contra objetivo declarado ("este elemento falha em direcionar atenção ao CTA primário, que era o objetivo"). No diálogo com o Claude Design, isso se traduz em uma regra operacional: toda instrução de iteração começa reafirmando o objetivo do artefato antes de pedir a mudança. Sem ancoragem no objetivo, o modelo tende a aplicar a literalidade do pedido em vez do espírito — executando com precisão o que foi pedido e não o que era necessário.

**Aplicado em:** Módulo 3 (ciclo de iteração); Módulo 6 (qualidade das seis peças de portfólio).

### 2.2 Framework DIE — Describe / Interpret / Evaluate

Originário da educação artística (Edmund Feldman, *Art Criticism*), o método DIE separa três operações que tendemos a colapsar em uma: **descrever** o que está visualmente presente, **interpretar** o efeito perceptual e funcional que esse estado gera, e só então **avaliar** contra um critério explícito. Aplicado ao ciclo de iteração com IA, vira protocolo de prompt: "descreva o que vê no hero atual; interprete o efeito que isso gera no primeiro segundo de leitura; avalie contra o objetivo de fazer o visitante entender o produto sem rolar a página; proponha três alternativas". Esse formato extrai análise mais cirúrgica do que um pedido direto de melhoria, porque obriga o modelo a separar diagnóstico de solução.

**Aplicado em:** Módulo 3 (protocolo de prompt para análise e iteração).

### 2.3 Specificity em feedback

A regra de maior alavancagem para iteração via IA: feedback genérico ("melhore o espaçamento") produz mudanças genéricas; feedback específico ("reduza o gap entre cards de 24px para 16px e aumente o padding interno de 16px para 20px") produz mudança previsível. A diferença não é apenas de clareza — é que feedback específico transfere a decisão de design para o praticante em vez de delegá-la ao modelo. Para um ciclo iterativo controlado, essa é a distribuição correta de responsabilidade.

**Aplicado em:** Módulo 3 (iteração via chat e comentários inline); Módulo 7 (revisão de diff pós-handoff).

### 2.4 Moodboard com intencionalidade (Munari)

Bruno Munari, em *Design as Art*, distingue inspiração como acúmulo difuso de "boa forma" da inspiração como recorte intencional para resolver um problema concreto. Um moodboard útil como input para o Claude Design não é uma coleção de imagens que "parecem certas" — é uma seleção que responde a uma pergunta específica ("que vocabulário visual transmite confiança institucional sem parecer frio?") com três a cinco referências que iluminam aspectos diferentes dessa resposta. Mais do que isso tende a gerar ruído. A prática recomendada é anotar cada referência com a pergunta que ela responde antes de fazer o upload.

**Aplicado em:** Módulo 4 (uso de referências visuais como input).

### 2.5 Audit competitivo como input estruturado

O método do Nielsen Norman Group propõe avaliar produtos concorrentes em dimensões fixas — navegação, hierarquia, densidade informacional, vocabulário visual — e tabular a comparação. Esse tabelamento, quando inserido como contexto no Claude Design, funciona significativamente melhor do que descrições prosadas: transforma referência em estrutura, e estrutura é o formato que o modelo processa com maior fidelidade. A tabela comparativa instrui o que evitar e o que replicar com maior precisão do que texto livre.

**Aplicado em:** Módulo 4 (input estruturado de contexto competitivo); Módulo 6, entrega 3 (exploração de direções).

### 2.6 Pixel-perfect vs. design intent (Cap Watkins)

Cap Watkins propõe uma escala para avaliar discrepâncias entre design e implementação: diferenças que afetam *intent* (hierarquia errada, CTA invisível, acessibilidade quebrada) são bloqueadoras; diferenças cosméticas de 2px ou variação mínima de matiz raramente justificam o custo de correção. Ao revisar handoffs gerados por IA, aplicar essa escala protege contra dois extremos igualmente improdutivos: aceitar todo drift sem revisão (ignorar problemas de intent) ou exigir pixel-perfect em tudo (consumir tempo em ajustes de impacto nulo). Documentar a escala adotada no README do projeto é hábito profissional relevante.

**Aplicado em:** Módulo 7 (revisão e aprovação do diff pós-handoff).

**Bibliografia da seção:**
- Adam Connor & Aaron Irizarry, *Discussing Design: Improving Communication and Collaboration Through Critique* (O'Reilly, 2015).
- Edmund Burke Feldman, *Practical Art Criticism* (Prentice Hall, 1994).
- IDEO, *Design Kit: Methods*. https://www.designkit.org/methods
- Bruno Munari, *Design as Art* (1966; Penguin Modern Classics, 2008).
- Nielsen Norman Group, *Competitive Usability Evaluations*. https://www.nngroup.com/articles/competitive-usability-evaluations/
- Stephen Anderson, *Seductive Interaction Design* (New Riders, 2011).
- Cap Watkins, *The Sliding Scale of Giving a F*ck*. https://capwatkins.com/blog/the-sliding-scale-of-giving-a-fuck

---

## 3. Sistemas de design

### 3.1 Atomic Design (Brad Frost)

Frost organiza um sistema visual em cinco níveis hierárquicos: *atoms* (tokens elementares — cores, fontes, espaçamentos), *molecules* (combinações simples — label + input + botão de busca), *organisms* (composições autossuficientes — header completo, card de produto), *templates* (estruturas de página sem conteúdo real) e *pages* (templates preenchidos com conteúdo real). A relevância para o Claude Design é dupla. Primeiro, ao alimentar o design system organizacional, organizar os assets nessa taxonomia produz extração mais limpa e coerente do que despejar arquivos sem estrutura. Segundo, ao iterar via Remix, instruir mudanças no nível correto ("ajuste o token de spacing-md no nível de atoms, não apenas nos cards") evita inconsistências de escopo que se propagam por toda a cadeia.

**Aplicado em:** Módulo 5 (organização de assets para setup do design system).

### 3.2 Semântica de design tokens

O W3C Design Tokens Community Group e Nathan Curtis (EightShapes) consolidaram a distinção entre três camadas de tokens: **primitive** (`color-blue-500`, `size-16`), **semantic** (`color-brand-primary`, `space-md`) e **component** (`button-primary-bg`, `card-padding`). A camada semântica é a que confere longevidade ao sistema, porque desacopla intenção de implementação — é possível trocar a cor primária de azul para verde alterando apenas o token semântico, sem tocar em cada componente individualmente. Ao subir um codebase ao Claude Design, vale verificar se essa estratificação está presente no repositório; se não estiver, o modelo tenderá a inventar tokens semânticos que podem conflitar com o vocabulário interno da equipe.

**Aplicado em:** Módulo 5 (estruturação de codebase antes do upload); Módulo 7 (handoff como aplicação de contrato de tokens).

### 3.3 Sistema versus biblioteca

Nathan Curtis e Dan Mall enfatizam que um *design system* não é uma biblioteca de componentes — é um produto vivo com guidelines, princípios, governança e versionamento. O Claude Design extrai automaticamente a porção *biblioteca* (componentes, tokens, padrões visuais), mas a porção *sistema* — quando usar qual componente, qual é o tom de voz, quais são os princípios de decisão — permanece responsabilidade humana. Essa distinção tem implicação prática: sem documentação mínima da camada de sistema, o design system publicado garante consistência visual mas não consistência de decisão. A camada de sistema pode ser documentada de forma enxuta como um documento de princípios de uma página, sem necessidade de governança elaborada.

**Aplicado em:** Módulo 5 (delimitação do escopo do setup; planejamento do que documentar além do que o Claude extrai automaticamente).

### 3.4 Sub-marca: quando criar sistema novo vs. variante (Neumeier)

Marty Neumeier, em *The Brand Gap*, oferece um critério de decisão direto: se a sub-entidade compartilha **valores e voz** mas se distingue por **público ou produto**, é variante (Remix com paleta alternativa dentro do mesmo sistema). Se diverge em **valores ou posicionamento**, é marca separada (segundo sistema). Aplicar esse teste antes de criar sistemas adicionais no Claude Design evita tanto a fragmentação desnecessária (múltiplos sistemas para o que poderia ser variante) quanto a compressão forçada (tentar cobrir marcas incompatíveis com um único sistema).

**Aplicado em:** Módulo 5 (decisão sobre número e estrutura dos sistemas da organização).

### 3.5 Design tokens como contrato design-engenharia

Quando o design system está bem estruturado com as três camadas de tokens (ver 3.2), o handoff deixa de ser tradução criativa e torna-se aplicação de contrato: o receptor — Claude Code ou o engenheiro — mapeia tokens do bundle para tokens do projeto sem precisar interpretar intenções. Quando o sistema é mal estruturado, cada componente do handoff exige interpretação individual, multiplicando inconsistências. A consequência direta: o investimento na qualidade do design system no Módulo 5 retorna na eficiência do handoff no Módulo 7. Os dois módulos não são independentes.

**Aplicado em:** Módulo 7 (handoff para Claude Code e revisão do diff resultante).

**Bibliografia da seção:**
- Brad Frost, *Atomic Design* (2016). https://atomicdesign.bradfrost.com
- Nathan Curtis, *Naming Tokens in Design Systems* (EightShapes Medium). https://medium.com/eightshapes-llc/naming-tokens-in-design-systems-9e86c7444676
- W3C Design Tokens Community Group. https://www.designtokens.org
- Dan Mall, *Design That Scales: Creating a Sustainable Design System Practice* (Smashing, 2024).
- Marty Neumeier, *The Brand Gap* (rev. ed. New Riders, 2005).

---

## 4. Formatos de entrega

### 4.1 Microinteractions (Dan Saffer) — protótipos

Saffer define microinteraction como um momento contido com quatro partes: *trigger* (o que inicia a interação), *rules* (o que acontece em consequência), *feedback* (como o usuário percebe que algo aconteceu) e *loops/modes* (o que muda após o ciclo completar). Prompts que explicitam as quatro partes para cada interação produzem protótipos com comportamento previsível e auditável. Sem essa decomposição, microinterações tendem a ser genéricas ou inconsistentes entre componentes equivalentes — dois botões do mesmo tipo com animações de click diferentes, por exemplo.

**Aplicado em:** Módulo 6, entrega 1 (protótipo interativo de fluxo de onboarding).

### 4.2 Information Architecture — wireframes (Rosenfeld, Morville, Arango)

Wireframe não é "mockup sem cor" — é a manifestação visual de uma arquitetura de informação subjacente. Os autores de *Information Architecture for the Web and Beyond* propõem quatro componentes estruturais: sistemas de organização (como o conteúdo é agrupado), de rotulagem (que palavras nomeiam cada grupo), de navegação (como o usuário se move entre grupos) e de busca (como o usuário localiza conteúdo específico). Definir essas quatro dimensões antes de gerar um wireframe — mesmo de forma informal e breve — evita o padrão comum de wireframes que parecem corretos visualmente mas falham em uso real por inconsistência estrutural.

**Aplicado em:** Módulo 6, entrega 2 (wireframe de produto SaaS).

### 4.3 Divergent thinking (IDEO) — exploração de direções

Gerar alternativas genuinamente distintas é uma habilidade contraintuitiva: produzir dez variações decentes é mais difícil do que produzir uma boa, porque exige suspender o julgamento de qualidade durante a geração. IDEO formaliza o ciclo divergir → convergir: na fase divergente, quantidade supera qualidade; na fase convergente, critério estruturado seleciona. Para exploração no Claude Design, o prompt que instrui "gere cinco direções esteticamente radicalmente distintas para o mesmo hero, sem otimizar para a melhor — variação é o objetivo" libera o modelo a sair do centro estatístico de suas saídas mais prováveis.

**Aplicado em:** Módulo 6, entrega 3 (exploração de três direções estéticas distintas).

### 4.4 Presentation Zen e narrativa visual (Garr Reynolds) — pitch decks

Reynolds argumenta que slide é o roteiro de um momento performático, não um documento auto-explicativo — e o erro mais frequente é tratá-lo como o segundo. O método: uma ideia por slide, imagem dominante, texto mínimo, arco narrativo clássico (situação → complicação → resolução). Para o Claude Design, instruir esse contrato explicitamente ("cada slide tem uma única afirmação como título; máximo 20 palavras de corpo; imagem ocupa pelo menos 50% da área") melhora drasticamente saídas que tendem ao padrão "slide-documento corporativo". O contrato de Reynolds é compatível com o tutorial oficial de apresentações do Claude Design, que instrui o mesmo padrão de minimalismo em slides com speaker notes para o conteúdo denso.

**Aplicado em:** Módulo 1, Fase 2 (se a primeira geração for um deck); Módulo 6, entrega 4 (pitch deck de 10 slides).

### 4.5 Retórica visual e modelo AIDA (Weinschenk) — marketing collateral

O modelo AIDA — *Attention, Interest, Desire, Action* — descreve a sequência funcional que uma peça de marketing precisa executar. Susan Weinschenk, em *100 Things Every Designer Needs to Know About People*, traduz esse modelo em padrões perceptuais verificados experimentalmente: saliência visual para Attention (movimento, contraste, faces), fluência de processamento para Interest (familiaridade, clareza), prova social e especificidade para Desire, fricção mínima e urgência calibrada para Action. Prompts ancorados nesses estágios — "esta landing precisa capturar atenção em 1 segundo, gerar interesse em 5, formar desejo no scroll do meio, conduzir à ação no final da página" — produzem peças com função clara em cada região da composição.

**Aplicado em:** Módulo 6, entrega 5 (marketing collateral — landing + post + story).

### 4.6 12 Princípios de animação e Material Motion — frontier design

Os 12 princípios de animação formulados por Frank Thomas e Ollie Johnston (Disney, *The Illusion of Life*) são a base teórica de praticamente toda animação de interface moderna. Os mais aplicáveis diretamente a UI são: *squash and stretch* (peso percebido de um elemento), *anticipation* (preparação visual antes de uma ação), *follow through* (continuidade de movimento após o ponto de parada) e *ease in/out* (aceleração e desaceleração natural). O Material Motion System operacionaliza esses princípios em curvas de easing e durações específicas para contextos de interface. Para frontier design no Claude Design — shaders, 3D, áudio reativo — ter esses princípios como referência ancora o que é gerado em vocabulário canônico em vez de novidade desorientada.

**Aplicado em:** Módulo 6, entrega 6 (frontier design com elemento interativo de fronteira).

**Bibliografia da seção:**
- Dan Saffer, *Microinteractions: Designing with Details* (O'Reilly, 2013).
- Louis Rosenfeld, Peter Morville, Jorge Arango, *Information Architecture: For the Web and Beyond* (4th ed., O'Reilly, 2015).
- Tim Brown / IDEO, *Change by Design* (HarperBusiness, 2009).
- Garr Reynolds, *Presentation Zen* (3rd ed., New Riders, 2019).
- Susan Weinschenk, *100 Things Every Designer Needs to Know About People* (2nd ed., New Riders, 2020).
- Frank Thomas & Ollie Johnston, *The Illusion of Life: Disney Animation* (Disney Editions, 1981).
- Google Material Design, *Motion*. https://m3.material.io/styles/motion

---

## 5. Handoff e implementação

### 5.1 Frontend Design como disciplina intermediária (Brad Frost)

Frost cunhou o termo *Frontend Design* para nomear o espaço entre design e engenharia que tradicionalmente fica órfão: tradução de tokens para código, definição de API de componente, tratamento sistemático de estados (default, hover, active, focus, disabled, loading, error, empty), responsividade real e comportamento de borda. Esse espaço é justamente onde handoffs gerados por IA podem falhar silenciosamente — o bundle pode ser visualmente fiel e funcionalmente incompleto. Inspecionar o diff sob a lente de Frontend Design — todos os estados foram gerados? os edge cases estão cobertos? a acessibilidade via teclado funciona? — é o checklist mínimo antes de aceitar a implementação como completa.

**Aplicado em:** Módulo 7 (inspeção do diff pós-handoff; critério de aprovação antes do README).

### 5.2 A evolução histórica de specs e handoff

O handoff design-código percorreu estágios progressivos: Zeplin (specs estáticas, anotadas manualmente), Figma Dev Mode (specs interativas com tokens extraídos automaticamente) e agora handoff IA→IA (bundle estruturado gerado por Claude Design, consumido por Claude Code). Cada estágio reduziu a fricção de transferência mas também concentrou a responsabilidade de controle de qualidade em menos pontos e acelerou a propagação de erros. A consequência prática: o checklist de inspeção humana ganha importância à medida que a automação aumenta, não o contrário.

**Aplicado em:** Módulo 7 (contextualização do posicionamento profissional do workflow Claude Design + Claude Code).

**Bibliografia da seção:**
- Brad Frost, *Frontend Design, React, and a Bridge over the Great Divide*. https://bradfrost.com/blog/post/frontend-design-react-and-a-bridge-over-the-great-divide/
- Shopify Polaris — referência de API de componentes em design system maduro. https://polaris.shopify.com
- Sarah Drasner, *Engineers & Designers: Collaboration is a Two-Way Street* (CSS-Tricks). https://css-tricks.com/engineers-designers-collaboration-two-way-street/

---

## 6. Prática profissional e governança

### 6.1 Ética de design e responsabilidade do praticante (Monteiro)

Mike Monteiro, em *Ruined by Design*, defende a tese de que designers são responsáveis pelo impacto do que constroem, mesmo quando executam pedidos de terceiros. Aplicada à IA generativa, a tese se intensifica: a velocidade de produção amplia tanto o alcance positivo quanto o negativo. Para o uso profissional do Claude Design, isso se traduz em três perguntas a fazer antes de aceitar um trabalho: o que esta peça está pedindo do usuário final? Há manipulação encoberta — dark patterns, urgência fabricada, fricção assimétrica? O ganho de velocidade está sendo usado para produzir mais coisa boa ou apenas mais coisa? Documentar esse exercício reflexivo diferencia o profissional do operador de ferramenta.

**Aplicado em:** Módulo 8 (guia executivo de uso profissional).

### 6.2 Inclusive Design (Microsoft; Kat Holmes)

O Inclusive Design Toolkit da Microsoft propõe três princípios: reconhecer a exclusão, aprender com a diversidade, resolver para um e estender para muitos. Kat Holmes, em *Mismatch*, complementa: deficiência não é atributo da pessoa — é o desencontro entre pessoa e ambiente projetado. Para o Claude Design, isso vai além de conformidade com WCAG: significa interrogar para quem o sistema padrão da ferramenta foi calibrado, quais contextos estão sub-representados nos defaults e quando instruir explicitamente desvios do padrão ("dimensione touch targets para uso com uma mão", "trate modo alto-contraste como variante de primeira classe, não como retrofit").

**Aplicado em:** Módulo 8 (guia executivo; critério de avaliação de entregáveis profissionais).

### 6.3 WCAG como piso, não teto

WCAG 2.1 AA é o piso legal e operacional para acessibilidade de interfaces. Acima dele existem camadas relevantes para entregáveis profissionais: acessibilidade cognitiva (Cognitive Accessibility Task Force do W3C), neurodiversidade, baixa alfabetização e contextos de baixa banda. Profissionalmente, posicionar Claude Design para um cliente requer explicitar qual nível de acessibilidade está sendo entregue e o que permanece fora do escopo. Essa transparência protege juridicamente e diferencia o trabalho de entregáveis genéricos.

**Aplicado em:** Módulo 8 (comunicação com clientes; guia executivo).

### 6.4 O risco estético do "AI-generated look"

Há um padrão visual emergente associado a saídas de IA generativa sem direcionamento explícito: gradientes pastel suaves, ilustrações vagamente isométricas, layouts excessivamente simétricos, vocabulário tipográfico genérico. Esse padrão é detectável por profissionais experientes e, em contextos que valorizam autoria e distinção de marca, opera como sinal negativo. O antídoto não é evitar a ferramenta — é forçar especificidade: design system bem estruturado com fontes e paleta proprietárias (Módulo 5), prompts ancorados em referências reais com decomposição explícita (Módulo 4) e crítica iterativa orientada a objetivo (Módulo 3). O risco é maior quando esses três módulos são subestimados.

**Aplicado em:** Módulos 2, 4, 5 (qualidade e especificidade de output); Módulo 8 (cláusula de risco no guia executivo).

### 6.5 Design sustentável (Tim Frick)

Tim Frick e o Sustainable Web Manifesto argumentam que cada decisão de design tem custo computacional — peso de página, energia de renderização, ciclo de vida de assets. Em IA generativa, soma-se o custo de inferência de cada geração. Tratar o consumo de tokens do Claude Design não apenas como orçamento financeiro mas também como variável de decisão ética é argumento que ganha tração crescente em RFPs corporativos e em conversas com clientes com compromissos de sustentabilidade.

**Aplicado em:** Módulo 8 (guia executivo; contextualização de custo de uso profissional).

**Bibliografia da seção:**
- Mike Monteiro, *Ruined by Design: How Designers Destroyed the World, and What We Can Do to Fix It* (2019).
- Microsoft Inclusive Design Toolkit. https://inclusive.microsoft.design
- Kat Holmes, *Mismatch: How Inclusion Shapes Design* (MIT Press, 2018).
- W3C Web Accessibility Initiative — *Cognitive Accessibility at W3C*. https://www.w3.org/WAI/cognitive/
- Tim Frick, *Designing for Sustainability* (O'Reilly, 2016).
- Sustainable Web Manifesto. https://www.sustainablewebmanifesto.com

---

*Documento iniciado em 20 de maio de 2026. Expandir conforme novos conceitos forem incorporados ao longo dos módulos.*
