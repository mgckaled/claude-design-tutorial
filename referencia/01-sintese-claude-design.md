# Síntese de referência — Claude Design

Documento de consulta estratégica e contextual sobre a ferramenta. Serve como base factual para decisões sobre capacidade, limite e posicionamento. Detalhes operacionais, de interface e de fluxo de trabalho estão em `referencia/03-interface-e-funcionalidades.md`.

---

## 1. Identificação

Claude Design é um produto da **Anthropic Labs** lançado em **17 de abril de 2026**, em research preview, acessível em **claude.ai/design**. É um workspace visual no qual o usuário descreve em linguagem natural o que deseja produzir e a ferramenta gera o resultado em uma tela (canvas) ao lado de uma interface de chat. O motor é o **Claude Opus 4.7**, modelo otimizado para tarefas visuais.

## 2. O que se pode produzir

- Protótipos interativos a partir de mockups estáticos
- Wireframes e mockups de produto
- Explorações de design (múltiplas direções rapidamente)
- Pitch decks e apresentações
- Material de marketing (landing pages, peças sociais, visuais de campanha)
- Frontier design: protótipos com voz, vídeo, shaders, 3D e IA embutida

## 3. Design system

Configurado **uma vez por organização**, é a alavanca mais relevante para a qualidade dos resultados. Sem um design system publicado, a saída tende a ser "funcional, mas genérica". Pode ser extraído de codebase existente (especialmente com Tailwind, CSS variables ou shadcn), de arquivos de design existentes, ou de um conjunto manual de tokens (cores, fontes, espaçamentos, componentes). Suporta múltiplos sistemas — útil para sub-marcas ou produtos distintos — e pode ser refinado a qualquer momento via "Remix". Configuração operacional detalhada em `03-interface-e-funcionalidades.md`.

## 4. Acesso e limites

- Disponível para planos **Pro, Max, Team e Enterprise**. Indisponível no Free.
- Enterprise: **off por padrão**; admin habilita em Organization Settings → Capabilities.
- Uso **medido separadamente** do chat e do Claude Code, com cota semanal por usuário.
- Possibilidade de "extra usage" em planos pagos para ultrapassar o limite.

## 5. Limitações conhecidas (research preview)

- Comentários inline podem desaparecer antes de serem lidos pelo Claude — workaround: colar o texto no chat.
- Erros de salvamento no modo compacto — alternar para full view.
- Lentidão ao importar codebases muito grandes — apontar para subdiretórios específicos.
- Erros "chat upstream" — abrir nova aba de chat dentro do mesmo projeto.
- Sem audit logs, sem admin usage reporting, sem suporte a data residency.
- Apenas web (sem app nativo, sem offline).
- Sem import/export nativo de Figma (`.fig`).
- Biblioteca de imagens stock inexistente.

## 6. Posicionamento competitivo

Claude Design **não substitui** Figma nem Canva. Comprime drasticamente a fase de "página em branco até primeiro rascunho". Padrão de uso emergente: primeiro rascunho no Claude Design → refino pixel-precise no Figma (UI crítica) ou no Canva (marketing) → implementação via Claude Code.

---

## 7. Glossário — termos de design

Termos recorrentes na documentação oficial e nos tutoriais, ordenados por afinidade conceitual.

---

**Wireframe**
Esquema estrutural de baixa fidelidade de uma tela: representa a disposição de elementos (cabeçalho, navegação, conteúdo, botões) sem preocupação estética — sem cores definitivas, sem tipografia final, sem imagens reais. O objetivo é comunicar estrutura e hierarquia de forma rápida e descartável. Pode ser um rascunho em papel ou um arquivo digital monocromático. Antecede o mockup na ordem de fidelidade.

**Mockup estático**
Representação visual de alta fidelidade de uma interface, com cores, tipografia e conteúdo aproximados do resultado final, porém sem interatividade. Mostra como algo vai *parecer*, não como vai *funcionar*. Gerado tipicamente em Figma, Sketch ou, no caso do Claude Design, como saída de uma geração. "Estático" distingue do protótipo: é uma imagem ou arquivo inerte.

**Mockup de produto**
Mockup que representa uma interface de produto digital — app, SaaS, ferramenta interna — em contraste com mockups de marketing (ex: mockup de embalagem ou camiseta). A ênfase está na interface funcional: componentes, estados, fluxo. É o tipo dominante nos workflows do Claude Design voltados a PMs e designers de produto.

**Protótipo interativo**
Versão navegável de um design na qual o usuário pode clicar, preencher campos e transitar entre telas. Simula o comportamento do produto sem código de produção. No Claude Design, protótipos são gerados como HTML interativo — não slides, não imagens.

**User flow**
Mapeamento do caminho que um usuário percorre para completar uma tarefa dentro de um produto. Representa a sequência de telas e os pontos de decisão (ex: "acessa o dashboard → clica em 'novo projeto' → preenche formulário → confirma → vê confirmação"). Difere do wireframe: o user flow mostra *a jornada*, o wireframe mostra *o layout de uma tela específica*.

**Design system**
Sistema de referência que consolida os elementos visuais e de interação reutilizáveis de um produto ou marca: paleta de cores, escala tipográfica, espaçamentos, componentes (botões, cards, modais, formulários) e padrões de layout. No Claude Design, é configurado uma vez por organização e passa a ser aplicado automaticamente a todos os projetos subsequentes.

**Handoff**
Processo de transferência formal de um design concluído para a equipe de engenharia. Inclui especificações técnicas precisas (valores de espaçamento, cores em hex/tokens, tipografia em pt/rem, estados de interação) e assets exportados, de forma que a implementação possa ocorrer sem ambiguidade ou idas e vindas. No Claude Design, o handoff é o export estruturado para Claude Code — um bundle com arquivos de design, histórico do chat e README instrucional.

**Design lead**
Profissional sênior de design responsável por validar a consistência das decisões de design, garantir aderência ao design system, orientar a equipe e fazer a ponte entre design e produto/engenharia. No contexto do Claude Design, é quem configura o design system organizacional e valida que protótipos gerados usam os componentes corretos antes do handoff.

**Pitch deck**
Apresentação de slides usada para comunicar uma ideia, produto ou empresa a investidores, clientes ou parceiros. Estrutura típica: problema, solução, mercado, produto, tração, equipe e pedido (investimento ou contrato). Geralmente entre 10 e 15 slides. É um dos casos de uso mais citados no material oficial do Claude Design.

**Meeting prep deck**
Apresentação preparada especificamente para uma reunião com um cliente ou stakeholder, personalizada com contexto daquela conta ou projeto — frequentemente co-branded com o logo do cliente. Difere de um deck genérico por ser situacional e customizado. A documentação oficial da Anthropic cita esse uso como um dos mais frequentes internamente.

**All-hands**
Reunião periódica de toda a empresa (ou de um departamento inteiro) em que a liderança apresenta resultados, estratégia e atualizações relevantes. O deck de all-hands é uma apresentação interna voltada a um público amplo e heterogêneo, o que exige clareza e síntese acima de qualquer outro formato de apresentação corporativa.

---

## 8. Fontes consultadas

### Fontes oficiais da Anthropic (8)

**Artigo de lançamento**
- Anthropic. *Introducing Claude Design by Anthropic Labs* (17 abr. 2026). https://www.anthropic.com/news/claude-design-anthropic-labs

**Vídeo oficial**
- Anthropic. *Introducing Claude Design by Anthropic Labs* [vídeo] (17 abr. 2026). https://www.youtube.com/watch?v=t_LBECIQQqs

**Documentação de suporte (support.claude.com)**
- *Get started with Claude Design*. https://support.claude.com/en/articles/14604416-get-started-with-claude-design
- *Set up your design system in Claude Design*. https://support.claude.com/en/articles/14604397-set-up-your-design-system-in-claude-design
- *Claude Design admin guide for Team and Enterprise plans*. https://support.claude.com/en/articles/14604406-claude-design-admin-guide-for-team-and-enterprise-plans
- *Claude Design subscription usage and pricing*. https://support.claude.com/en/articles/14667344-claude-design-subscription-usage-and-pricing

**Tutoriais oficiais (claude.com/resources/tutorials)**
- *Using Claude Design for prototypes and UX*. https://claude.com/resources/tutorials/using-claude-design-for-prototypes-and-ux
- *Using Claude Design for presentations and slide decks*. https://claude.com/resources/tutorials/using-claude-design-for-presentations-and-slide-decks

### Fontes secundárias

- Anthropic. *Introducing Anthropic Labs* (13 jan. 2026). https://www.anthropic.com/news/introducing-anthropic-labs
- DataCamp. *What Is Claude Design? Anthropic's AI Design Tool Explained* (28 abr. 2026). https://www.datacamp.com/blog/claude-design
- Sagnik Bhattacharya. *How to Use Claude Design: Pitch Decks, Mockups, and Claude Code Handoffs (2026)* (21 abr. 2026). https://sagnikbhattacharya.com/blog/claude-design

---

*Síntese consolidada em 20 de maio de 2026. Sujeita a revisão conforme a ferramenta evolui — Claude Design segue em research preview.*
