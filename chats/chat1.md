# Landing page Janice Grutzmann

_Started 2026-07-14 01:25 UTC_

---

## User

Crie uma landing page completa em HTML/CSS/JS para Janice Grutzmann, terapeuta holística
em Passo Fundo/RS.

IDENTIDADE VISUAL (baseada no Instagram real @terapeutaholisticajanice, conta verificada,
2K+ seguidores, 1000+ posts):
Marca pessoal forte e elaborada — ela já investe pesado em conteúdo. Estética séria e
sofisticada: fundo preto/neutro escuro, tipografia elegante, texto de impacto emocional
com paleta rosa/roxo em destaque (ela usa magenta/rosa forte em textos de reflexão tipo
"Você está se moldando pra agradar os outros?"). Fotos dela são profissionais, de óculos,
em ambientes clean. Replique esse tom — mais "marca pessoal de autoridade" do que "site
de clínica comum".

SERVIÇOS/ESPECIALIDADES (destaques do Instagram dela): Psicoterapia, Constelação
Familiar, Radiestesia, Mapa Astral, Numerologia, Mantras. Ela usa a frase "Transformando
Vidas Através de Psicoterapia, Constelação e Radiestesia" e menciona +15.000 clientes
atendidos — use esse número como prova de autoridade.

LOCALIZAÇÃO: Passo Fundo/RS.

ESTRUTURA DA PÁGINA:
1. Hero — headline de impacto emocional/reflexivo (no estilo dela: pergunta que provoca),
   foto dela, CTA WhatsApp
2. Sobre ("Quem sou") — bio + foto + os +15.000 clientes atendidos como prova de
   autoridade
3. Especialidades — cards com IMAGEM DE FUNDO REAL (não ícone) pra cada uma: Constelação
   Familiar, Radiestesia, Mapa Astral, Numerologia, Mantras — mesma estrutura de
   categorias de destaque que ela usa no Instagram
4. Como Funciona (3 passos) — 1) Chama no WhatsApp, 2) Agenda sua sessão, 3)
   Transformação/resultado — ícones SVG inline na cor rosa/magenta de destaque
5. Depoimentos ("Feedbacks") + Badge de nota do Google — pill discreto, placeholder se
   não tiver o número ainda
6. FAQ (acordeão em JS puro) — 4-5 perguntas: o que é constelação familiar, atendimento é
   presencial ou online, quanto tempo dura uma sessão, com que frequência fazer, sigilo
   do atendimento
7. CTA final + rodapé — Instagram (@terapeutaholisticajanice), WhatsApp
   +55 54 99999-4601, horário de atendimento

REGRAS TÉCNICAS:
- Mobile-first
- Botão flutuante de WhatsApp fixo
- CTA de WhatsApp com mensagem pré-preenchida em cada card
- Meta tags Open Graph completas no <head>
- Capriche ao máximo no clima "autoridade/transformação" que a marca dela já tem —
  é o oposto do tom simples da Nice, não misturar os dois estilos

## Assistant

_[tool: copy_starter_component]_

_[tool: dc_write]_

_[tool: ready_for_verification]_

## User

Check didn’t complete

## Assistant

## User

continue

## Assistant

_[tool: ready_for_verification]_

Landing page pronta e reenviada para revisão. Destaques:

- Hero escuro com headline reflexiva em magenta, badge "+15.000 clientes"
- Cards de especialidades com slots de imagem — arraste as fotos reais dela para preenchê-los (hero, sobre e os 6 cards)
- FAQ em acordeão, depoimentos com badge Google (nota ajustável nos Tweaks), botão flutuante de WhatsApp e mensagens pré-preenchidas por serviço

Próximo passo: adicionar as fotos reais e confirmar a nota do Google e o horário de atendimento (usei seg–sex, 9h–19h como placeholder).

## User

tenha uma última sessão toda preta é para ir uma foto ali mas remove ela

## Assistant

_[tool: dc_html_str_replace]_

_[tool: ready_for_verification]_

Adicionada a sessão final toda preta (vazia, sem foto) no fim da página, antes do rodapé flutuante.

