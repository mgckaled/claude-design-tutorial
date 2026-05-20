# Interface e funcionalidades — Claude Design

Documento de consulta operacional. Descreve em detalhe cada componente da interface, os modos de criação, os mecanismos de iteração, os tipos de input aceitos, os formatos de exportação e os fluxos de trabalho documentados. Para identificação, posicionamento e limites da ferramenta, consultar `referencia/01-sintese-claude-design.md`.

---

## 1. Visão geral da interface

A interface do Claude Design, na versão research preview, organiza-se em duas camadas sequenciais. A primeira é o **painel de criação de projetos**, apresentado ao usuário antes de qualquer geração, onde se define o tipo de entregável, o nome do projeto e as opções de configuração relevantes ao modo escolhido. A segunda é o **workspace de projeto**, acessado após a criação, que divide a tela em área de chat à esquerda e canvas à direita.

---

## 2. Painel de criação de projetos

Ao acessar `claude.ai/design`, o usuário encontra um painel com quatro cards de seleção de modo, dispostos na aba esquerda da tela. Cada card representa uma intenção de entregável distinta e expõe configurações específicas ao ser selecionado. Todos os modos compartilham dois campos comuns: o campo para definição do nome do projeto e o botão de seleção do design system organizacional. O botão "Criar" permanece inativo até que o nome do projeto seja preenchido.

### 2.1 Prototype

O modo Prototype destina-se à criação de interfaces de produto clicáveis e navegáveis — protótipos funcionais que simulam o comportamento de um app ou sistema sem requerer código de produção. Além dos campos comuns, este modo apresenta a seleção de **nível de fidelidade**, com duas opções mutuamente exclusivas.

**Wireframe** instrui o modelo a produzir um esquema estrutural de baixa fidelidade: disposição de elementos, hierarquia de informação e navegação entre telas sem aplicação de identidade visual. Cores, tipografia e assets da marca são deliberadamente omitidos. É o modo adequado quando o objetivo é validar estrutura e fluxo antes de qualquer decisão estética, ou quando a velocidade de iteração é prioritária sobre o acabamento.

**High fidelity** instrui o modelo a aplicar o design system configurado na organização e produzir mockups com paleta real, tipografia, componentes e espaçamentos consistentes com a identidade da marca. Quando um codebase está vinculado ao projeto, o output utiliza os componentes que já existem no repositório, referenciáveis pelo nome nos prompts. É o modo adequado para geração de protótipos destinados a design review, apresentação a stakeholders ou handoff para engenharia.

### 2.2 Slide Deck

O modo Slide Deck destina-se à criação de apresentações estruturadas em slides. Os entregáveis são gerados como HTML interativo no canvas — não como slides estáticos —, o que possibilita animações entre slides para fins de storytelling. O arquivo PPTX exportado contém slides com texto editável (não imagens achatadas), mas não preserva animações; o HTML standalone exportado mantém a interatividade completa.

Além dos campos comuns, este modo expõe a opção **"Use speaker notes (less text on slides)"**. Quando habilitada, o modelo distribui o conteúdo textual denso para as notas de orador, mantendo os slides com menos texto e maior peso visual. O resultado segue a boa prática de apresentações de alto impacto: slides minimalistas para a audiência, roteiro completo para o apresentador. As notas ficam acessíveis no HTML exportado e no PPTX.

### 2.3 From Template

O modo From Template oferece ponto de partida em templates curados, em vez de tela em branco. Além dos campos comuns, este modo expõe a opção **"Timeline based motion design"**. Quando habilitada, o modelo utiliza a engine de animação interna do Claude Design — implementada no componente `animations.jsx` com arquitetura Stage + Sprite + scrubber + Easing — para produzir sequências animadas com controle de keyframes. O resultado são motion graphics, transições cinematográficas e animações sequenciadas comparáveis às produzidas por ferramentas como Remotion. Esta opção é a via de acesso ao que a documentação oficial denomina "frontier design". Deve ser ativada exclusivamente quando o entregável for explicitamente animado; para apresentações ou protótipos estáticos, o overhead não agrega valor.

### 2.4 Other

O modo Other é o modo de uso geral, destinado a qualquer entregável que não se enquadre nas três categorias anteriores: landing pages, one-pagers, infográficos, materiais de marketing (peças para redes sociais, headers de e-mail, blog covers) e documentos executivos. Apresenta os campos comuns e uma opção adicional cuja label não foi confirmada no levantamento atual — a ser documentada em revisão futura deste arquivo.

---

## 3. Workspace de projeto

Após a criação, o usuário é conduzido ao workspace, composto por duas áreas principais.

O **painel de chat**, posicionado à esquerda, é a interface de linguagem natural com o modelo. Contém um composer de prompt com suporte a anexos de contexto, botões de atalho para ações frequentes (como "Make a deck" ou "Make a prototype", adaptados ao tipo de projeto) e o histórico da conversa com o Claude. É também onde o modelo narra as fases de geração e exibe mensagens de status durante o processamento.

O **canvas**, posicionado à direita, é a área de renderização viva do design. Exibe o entregável gerado em HTML interativo, atualizado em tempo real à medida que o modelo produz ou edita o conteúdo. A barra de ferramentas superior do canvas expõe os controles de iteração detalhados na seção seguinte.

Adicionalmente, o painel de chat expõe quatro botões de anexo de contexto, descritos na seção 5.

---

## 4. Mecânica de iteração

O workflow de refinamento no Claude Design distribui-se por cinco mecanismos complementares, cada um adequado a um escopo e granularidade de mudança distintos.

### 4.1 Chat

O chat é o mecanismo indicado para alterações estruturais, estéticas amplas ou qualquer instrução que requeira contexto ou explicação. Exemplos de uso adequado incluem mudança de esquema de cores, reorganização de seções inteiras, adição de novas áreas de conteúdo, solicitação de variações de layout e pedidos ao modelo para revisar o design quanto a acessibilidade ou hierarquia visual. Instruções de chat afetam o design como um todo, não um elemento específico. O modelo também pode ser instruído a propagar uma mudança feita em um elemento para todos os elementos equivalentes no design.

### 4.2 Comentários inline

Os comentários inline permitem ao usuário clicar diretamente sobre um elemento específico no canvas e registrar uma instrução contextual. O modelo lê o elemento selecionado em conjunto com a nota e aplica a mudança com escopo restrito àquele componente, sem afetar o restante do design. É o mecanismo mais preciso para solicitações do tipo "reduzir o padding deste botão", "converter este grupo de radio buttons em dropdown" ou "aplicar a cor de destaque primária aqui". Limitação conhecida: comentários inline podem desaparecer antes de serem processados pelo modelo em algumas sessões — o workaround documentado é colar o texto diretamente no chat.

### 4.3 Tweaks

O painel Tweaks, acessível pela barra superior do canvas, não é um conjunto fixo de controles pré-definidos. Trata-se de um composer que solicita ao usuário quais controles deseja gerar. O usuário descreve os ajustes de interesse — por exemplo, "slider para border-radius, color picker para cor de acento" — e o modelo gera esses controles customizados especificamente para o design em questão, com atualização ao vivo no canvas. A abordagem é deliberadamente flexível: como cada design requer ajustes diferentes, controles gerados sob demanda são mais úteis do que um painel padronizado.

### 4.4 Edição direta de texto

A edição direta permite ao usuário clicar em qualquer elemento de texto no canvas e substituir o conteúdo imediatamente, sem envolver o modelo. Não há chamada à IA, não há regeneração. É o caminho mais rápido para correções de texto, ajustes de copy e substituições pontuais de conteúdo.

### 4.5 Draw

A ferramenta Draw permite ao usuário desenhar sobre o canvas como instrução visual. É indicada quando descrever uma alteração de layout em linguagem natural é menos eficiente do que desenhar uma seta ou esboçar uma disposição. O modelo interpreta o esboço como parte da próxima instrução de edição e aplica a mudança correspondente.

Os controles de Desfazer e Refazer na barra superior do canvas permitem reverter passes de edição inteiros, não apenas teclas individuais. Edições provenientes de qualquer um dos cinco mecanismos acima são empilhadas como chips no composer antes do envio, possibilitando ao usuário remover qualquer instrução indesejada antes de confirmar.

---

## 5. Inputs e contexto de projeto

O painel de chat expõe quatro botões de anexo de contexto que podem ser utilizados antes ou durante uma sessão. A documentação oficial afirma que "designs grounded in real context turn out better"; a ausência de contexto produz outputs funcionais, porém sem identidade visual da marca.

### 5.1 Design System

Permite ao usuário associar o design system organizacional ao projeto. Quando publicado, o sistema é aplicado automaticamente a todas as gerações — sem necessidade de mencionar paleta, tipografia ou componentes nos prompts. Pode ser fornecido como arquivo de tokens, biblioteca Figma ou repositório de sistema de design.

### 5.2 Codebase

Permite vincular um repositório de código ao projeto, via URL do GitHub ou upload de diretório local. Ao importar, o modelo analisa a estrutura de componentes, o sistema de estilos (Tailwind, CSS Modules, styled-components, CSS variables), os padrões de framework (state management, hooks, convenções de arquivo) e a organização de diretórios. Com o codebase vinculado, prompts podem referenciar componentes pelo nome e os outputs chegam alinhados ao que já existe em produção.

Restrições de performance: as pastas `.git` e `node_modules` devem ser excluídas do upload. Para monorepos ou bases com mais de cem contribuidores ativos, recomenda-se vincular apenas o subdiretório do componente relevante, pois o navegador não lida bem com árvores de arquivos muito extensas.

### 5.3 Screenshot

Permite ao usuário carregar uma imagem de referência — um produto existente, uma landing page concorrente, uma tela de inspiração. O modelo infere a linguagem visual da imagem e a aplica ao design gerado. É o caminho de menor esforço para instruções do tipo "faça parecer com isto".

### 5.4 Figma

Permite importar um arquivo Figma ou URL de biblioteca. O modelo extrai cores, escala tipográfica, escala de espaçamentos e estrutura de componentes. A precisão da extração é maior quando o arquivo Figma utiliza estilos e variáveis nomeados; arquivos com muitos overrides inline e estilos aplicados diretamente produzem resultados menos previsíveis.

---

## 6. Exportação

O botão Export, acessível no canto superior direito do workspace, expõe seis destinos. A escolha do formato deve considerar o uso previsto do entregável.

**Download como ZIP** exporta os arquivos completos do projeto como gerados pelo modelo, incluindo o scaffold de apresentação (arquivo `.js` com a estrutura de navegação e scaling) e o código-fonte de cada slide ou tela. É o formato indicado quando se deseja manter os arquivos brutos para iteração fora do Claude Design.

**Export como PDF** produz uma exportação estática em qualidade vetorial, indicada para decks e one-pagers destinados a e-mail ou impressão.

**Export como PPTX** gera um arquivo PowerPoint nativo com slides contendo caixas de texto editáveis — não imagens achatadas —, de modo que qualquer membro da equipe pode ajustar um título ou substituir um dado diretamente no PowerPoint ou Keynote. Animações geradas no canvas não são preservadas neste formato.

**Send to Canva** transfere o design para o Canva como documento nativo, totalmente editável com colaboração em tempo real. É a via de handoff para equipes de marketing que trabalham no Canva. Esta integração foi lançada em parceria com a Canva no dia do lançamento da ferramenta.

**Export como HTML standalone** exporta um arquivo HTML autossuficiente com todos os assets embutidos, pronto para hospedagem em S3, Netlify, Cloudflare Pages ou qualquer servidor estático. Para projetos com voz, vídeo, shaders, 3D ou elementos de motion design, este formato inclui o runtime necessário para execução desses efeitos. É o único formato de exportação que preserva interatividade e animações integralmente.

**Handoff para Claude Code** é descrito em detalhe na seção seguinte.

---

## 7. Compartilhamento e colaboração

O compartilhamento no Claude Design tem escopo organizacional — não existem links públicos durante o research preview. O botão Share expõe quatro níveis de acesso: privado, visualização, comentário (padrão) e edição. No modo de edição, múltiplos usuários podem co-editar em interface de grupo, com o modelo respondendo a todos os participantes simultaneamente em uma conversa compartilhada. As opções "Duplicate Project" e "Duplicate as Template" permitem bifurcar o design para exploração de variantes ou salvá-lo como ponto de partida para projetos futuros.

---

## 8. Handoff para Claude Code

O handoff para Claude Code é o mecanismo de transferência do design para implementação em código. Ao selecionar esta opção no menu Export, o Claude Design gera um bundle contendo os arquivos de design, o histórico do chat da sessão e um README instrucional que descreve tokens do design system, limites de componentes e decisões de design registradas durante a iteração. O bundle é acompanhado de um prompt pronto para colar em uma sessão do Claude Code local ou do Claude Code Web.

Quando o codebase está vinculado ao projeto, o handoff é especialmente eficiente: o Claude Code já compreende os componentes e padrões utilizados no protótipo, reduzindo a distância entre "protótipo aprovado" e "feature implementada" de dias para horas.

**Boas práticas antes de exportar para Claude Code:** nomear componentes com clareza durante a iteração, pois os nomes são carregados no bundle; registrar decisões de design no chat com justificativas ("usamos tabs em vez de sidebar porque o usuário precisa ver todas as seções ao mesmo tempo"), pois esse raciocínio se torna contexto para a implementação; e solicitar ao Claude que demonstre como o design trata empty states, error states, loading states e variações de volume de dados antes de exportar, entregando ao engenheiro um spec mais completo.

---

## 9. Workflows documentados nos tutoriais oficiais

### Prototipagem de produto — end-to-end

Descrito no tutorial *Using Claude Design for prototypes and UX* (https://claude.com/resources/tutorials/using-claude-design-for-prototypes-and-ux), o workflow completo de prototipagem de produto envolve oito etapas. O PM redige o prompt descrevendo a feature; o Claude Design gera um protótipo inicial utilizando o design system e os componentes do codebase vinculado; o designer itera com comentários inline e chat; o PM compartilha o protótipo via link organizacional para design review assíncrono; o time discute e o modelo gera alternativas para os pontos contestados; o design lead valida a consistência com os componentes reais do produto; o design é exportado via handoff para Claude Code, carregando o protótipo, o histórico de chat e as decisões registradas; e o engenheiro implementa a feature a partir do protótipo, não do zero.

### Apresentações — boas práticas

Descrito no tutorial *Using Claude Design for presentations and slide decks* (https://claude.com/resources/tutorials/using-claude-design-for-presentations-and-slide-decks), o modelo gera apresentações como HTML interativo, o que possibilita animações para storytelling entre slides. A edição de conteúdo pode ser feita referenciando slides pelo número ("on slide 3, change…"), solicitando adição ou remoção de slides, pedindo gráficos e visualizações de dados embutidos, ou solicitando variações da estrutura completa do deck. Casos de uso internos documentados pela Anthropic incluem meeting prep decks personalizados por cliente, all-hands, co-branded partner proposals, executive readouts e board presentations.

---

## 10. Glossário — termos técnicos de interface

**Canvas**
Área de renderização à direita do workspace de projeto. Exibe o entregável gerado como HTML interativo, atualizado em tempo real durante a geração e a edição. É a superfície sobre a qual operam os mecanismos de iteração (comentários inline, Tweaks, edição direta, Draw).

**Tweaks**
Mecanismo de ajuste paramétrico do canvas, acessível pela barra superior do workspace. Diferentemente de painéis de sliders fixos, o Tweaks é um composer: o usuário descreve os controles que deseja e o modelo os gera dinamicamente para aquele design específico. Permite ajustes com feedback visual imediato, como alteração de border-radius, espaçamento ou cor de destaque.

**Comentário inline**
Instrução de edição contextual associada a um elemento específico do canvas. Ao clicar em um elemento e registrar um comentário, o modelo recebe tanto o elemento quanto a nota e aplica a mudança com escopo restrito, sem afetar o restante do design. Distingue-se do chat, que opera sobre o design como um todo.

**Fidelidade**
Grau de acabamento visual e detalhamento de um design. No painel de criação do modo Prototype, a fidelidade é configurada como Wireframe (baixa fidelidade, sem identidade visual) ou High fidelity (alta fidelidade, com design system aplicado). O conceito estrutura as decisões sobre quando gerar e o que gerar em cada fase de um projeto.

**Design system organizacional**
Configuração de nível de organização no Claude Design que extrai e consolida paleta de cores, escala tipográfica, espaçamentos e componentes a partir de ativos fornecidos (codebase, arquivos Figma, brand guidelines). Uma vez publicado, é aplicado automaticamente a todos os projetos criados na organização, sem necessidade de instruções explícitas nos prompts.

**Handoff bundle**
Pacote gerado pelo Claude Design ao exportar via "Handoff para Claude Code". Contém os arquivos de design do projeto, o histórico completo do chat e um README instrucional com tokens do design system e limites de componentes. É acompanhado de um prompt pronto para iniciar uma sessão no Claude Code local ou no Claude Code Web.

**Timeline-based motion design**
Modo de geração de animações sequenciadas disponível no painel de criação do modo From Template. Utiliza a engine interna `animations.jsx` — com arquitetura Stage + Sprite + scrubber + Easing — para produzir motion graphics com controle de keyframes. O resultado são sequências animadas comparáveis às de ferramentas especializadas como Remotion. Representa o que a documentação oficial denomina "frontier design".

**Speaker notes**
Notas de orador associadas a cada slide, visíveis ao apresentador mas não projetadas para a audiência. No modo Slide Deck, a opção "Use speaker notes" instrui o modelo a mover conteúdo textual denso para as notas, mantendo os slides com menos texto e maior impacto visual. As notas são preservadas no HTML exportado e no PPTX.

**OKLCH**
Espaço de cores perceptualmente uniforme utilizado pelo Claude Design internamente para definir paletas. As coordenadas são Lightness (luminosidade), Chroma (saturação) e Hue (matiz). A uniformidade perceptual garante que variações iguais nas coordenadas produzam variações visualmente equivalentes para o olho humano — propriedade útil para gerar paletas coerentes e previsíveis. Durante o processo de geração, o modelo declara as cores do design em notação OKLCH antes de produzir qualquer slide ou tela.

**Scaffold**
Arquivo de infraestrutura gerado pelo modelo como parte de uma apresentação ou protótipo. No caso de decks, o scaffold (`deck-stage.js` ou equivalente) implementa a estrutura de navegação entre slides, o sistema de scaling para diferentes resoluções e o chrome de apresentação. É gerado antes do conteúdo individual de cada slide e serve como fundação técnica sobre a qual o conteúdo é construído.

**Web capture**
Mecanismo de input que extrai elementos visuais diretamente de uma URL pública. Permite que protótipos se pareçam com o produto real ao importar tokens visuais (cores, tipografia, padrões de layout) da interface existente sem necessidade de upload manual de assets.

---

*Documento iniciado em 20 de maio de 2026. Será expandido progressivamente ao longo dos módulos do plano de estudo — Claude Design segue em research preview.*
