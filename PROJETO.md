# Operix — Pitch Deck

## Visao Geral

- **Startup:** Operix
- **Objetivo:** Digitalizar pequenas e medias industrias com monitoramento de maquinas + IA preditiva
- **Arquivo:** `index.html` (HTML unico, zero dependencias)
- **Estilo:** Bold Signal (fundo escuro #0e0e0e + laranja vibrante #FF5722)
- **Fontes:** Archivo Black (display) + Space Grotesk (body) — Google Fonts
- **Total de slides:** 11

---

## Estrutura dos Slides

| # | Slide | Conteudo | Elementos visuais |
|---|-------|----------|-------------------|
| 1 | Hero | "50% das industrias operam no escuro" | Big number, engrenagens animadas girando, silhueta de fabrica no fundo |
| 2 | Dor | "Decisoes baseadas em achismo" — 4 pain points | Layout split: cards com icones SVG (esquerda) + mockup de dashboard vazio/quebrado (direita) |
| 3 | Impacto | "R$ 73 bi perdidos por ano" | Big number, grafico de tendencia descendente no fundo, 3 cards de impacto com icones circulares |
| 4 | Persona | "Quem precisa da Operix" | Layout split: texto (esquerda) + accent card laranja com avatar SVG e perfil do gestor (direita) |
| 5 | Oportunidade | "+22% de produtividade" | Big number, 3 cards mostrando gap (Caras, Complexas, Ignoram PMEs) |
| 6 | Solucao | "Maquinas comuns. Decisoes inteligentes." | Diagrama de fluxo visual: Maquina -> Dispositivo -> Nuvem -> Dashboard |
| 7 | Dashboard | "Visibilidade total" | Mockup de app com barra de titulo, contadores animados, grafico de linha SVG animado, barras de eficiencia |
| 8 | IA Preditiva | "IA que previne antes de quebrar" | Layout split: 3 beneficios (esquerda) + grafico preditivo com zona de previsao, alerta "FALHA PREVISTA EM 5 DIAS" (direita) |
| 9 | Diferenciais | "Por que a Operix" | Layout split: texto (esquerda) + 4 icon cards (simples, baixo custo, foco PMEs, zero tecnico) (direita) |
| 10 | Modelo | "Receita recorrente" | Layout split: ciclo ROI animado (esquerda) + cards de Dispositivo e Plataforma SaaS (direita) |
| 11 | CTA | "OPERIX — Vamos conversar" | Accent card laranja centralizado com logo, frase de impacto e botao CTA |

---

## Decisoes de Design

- **Sem titulos tradicionais** em cada slide (boas praticas de pitch)
- **Sem agenda** no inicio
- **Big numbers** em destaque (50%, R$ 73 bi, +22%)
- **CTA forte** no final ("Vamos conversar")
- **Sem perguntas** nos slides
- **Pouco texto** por slide — maximo 4-6 bullet points
- **Icones SVG inline** em vez de emojis (mais profissional)
- **Contraste alto** (fundo escuro + laranja vibrante)
- **Slide 2 usa contraste visual** com slide 7: dashboard vazio (dor) vs dashboard preenchido (solucao)

---

## Funcionalidades Tecnicas

- **Navegacao:** Setas, Space, Page Up/Down, touch/swipe, scroll snap, nav dots
- **Animacoes:** Reveal on scroll (Intersection Observer), contadores animados, barras de progresso, SVG draw, engrenagens girando
- **Responsivo:** Breakpoints em 500px, 600px, 700px (height) e 600px, 768px (width)
- **Acessibilidade:** `prefers-reduced-motion`, aria-labels, navegacao por teclado
- **Zero dependencias:** Tudo inline (CSS + JS), so precisa de conexao para Google Fonts

---

## Como Apresentar

1. Abrir `index.html` em qualquer navegador (Chrome recomendado)
2. Usar setas do teclado ou Space para navegar
3. F11 para tela cheia
4. Funciona offline (exceto fontes — que tem fallback)

---

## Historico de Mudancas

- **v1:** Criacao inicial com 10 slides, estilo Bold Signal
- **v2:** Adicionados SVGs inline em todos os slides (icones, fabrica, dashboard mockup, flow diagram, persona avatar, graficos)
- **v3:** Corrigido slide 2 (layout split, dashboard vazio no lugar da ilustracao de fabrica), slide 3 (cards maiores), slide 5 (cards maiores), slide 9 (ciclo ROI + cards horizontais)
- **v4:** Adicionado slide 8 (IA Preditiva) com grafico de previsao de falha
- **v5:** Corrigida toda acentuacao (portugues)
- **v6:** Corrigido logo "PERIX" -> "OPERIX", label "MONITORA" cortado no SVG, texto "Reduz perdas" cortado, "industrial" com acento errado
- **v7:** Trocada ilustracao de fabrica (slide 2) por mockup de dashboard vazio/quebrado
