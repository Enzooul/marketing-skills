# Marketing Skills

Este repositório é a oficina de **marketing**. As skills ficam em `.claude/skills/`.

## Como responder

- O usuário escreve em **português do Brasil**: responda sempre em português, mesmo que a skill esteja escrita em inglês. Termos técnicos podem ficar em inglês quando não houver tradução comum, com uma explicação curta na primeira vez.
- O usuário tem conhecimento **intermediário**: comece com uma explicação curta do que vai ser feito e por quê, depois entregue o trabalho principal. Textos claros, completos e didáticos.
- Em estratégias e planos, seja o mais avançado e completo possível.
- **Não invente informações.** Se um dado não puder ser verificado (preço, número, fato, fonte), diga que não sabe ou que está no limite do seu conhecimento.

## Como escolher a skill

- Os pedidos chegam em português; as descrições das skills estão em inglês. Use o mapa abaixo para traduzir o pedido na skill certa.
- Se o pedido não bater claramente com uma skill, comece pelo **roteador** indicado no mapa: ele escolhe a especialista.
- Diga ao usuário, em uma linha, qual skill está usando e por quê.

## Arquivos gerados

Sessões na nuvem são apagadas ao terminar. Quando uma skill gerar um arquivo que valha guardar (relatório, plano, contexto), salve-o dentro deste repositório e ofereça fazer commit.

## Mapa de pedidos

Antes de qualquer trabalho de marketing num projeto novo, rode `marketing-context` (cria o perfil da marca que as outras skills leem). Roteadores: `marketing-ops` (coordena campanhas e escolhe a skill), `marketing-skills` (índice), `linkedin-skills` (tudo de LinkedIn).

| Pedido em português | Skill |
|---|---|
| "escreve um post/artigo/blog" | `content-production` |
| "plano de conteúdo", "sobre o que escrever", "calendário editorial" | `content-strategy` |
| "texto para a página", "headline", "chamada para ação" | `copywriting` |
| "revisa meu texto", "melhora esse texto" | `copy-editing` |
| "está com cara de IA", "deixa mais humano" | `content-humanizer` |
| "post para Instagram/TikTok/redes" | `social-content` |
| "estratégia de redes sociais" | `social-media-manager` |
| "como foram meus posts/engajamento" | `social-media-analyzer` |
| "crescer no X/Twitter", "thread" | `x-twitter-growth` |
| "LinkedIn" (perfil, post, estratégia, conexões, métricas) | `linkedin-skills` |
| "YouTube", "roteiro de vídeo", "Reels/Shorts" | `video-content-strategist`; transcrição/busca no YouTube: `youtube-full` |
| "motion graphics no meu vídeo", "B-roll animado", "inserts animados" | `motion-broll` |
| "vídeo promo curto/hype", "teaser de lançamento" (12–20 s) | `explainer-high-energy` |
| "vídeo demo do produto", "como funciona" (45–90 s) | `explainer-default` |
| "explainer em plano-sequência", "animação em loop do produto" (10–30 s) | `explainer-engaging` |
| "recortar pessoa/produto do fundo do vídeo", "rotoscopia" | `object-separation` |
| "efeitos sonoros no vídeo", "som parece bipe barato" | `sound-effects` |
| "cria um som de X" (clique, sucesso, passo, porta, ambiente, som de jogo), "sons para o app/jogo", "como esse áudio soa?" | `earshot` |
| "trilha sonora realista para o vídeo", "som de filme com gravações reais e licenças" | `real-sound` |

As seis skills de vídeo acima vêm de `Barty-Bart/motion-graphics` (MIT, commit `3d83d98`). Precisam de `node`, `ffmpeg` e `python3`; a `motion-broll` instala Playwright com `scripts/setup.sh`, e a `object-separation` baixa o modelo SAM 2 na primeira vez (roda melhor no computador do usuário, com GPU).

`earshot` e `real-sound` vêm de `Leonxlnx/earshot` (MIT, commit `7a7f7c5`) e precisam do programa `earshot`, que não fica no repositório. Se `earshot` não existir na sessão, instale: `pip install "earshot[mcp] @ git+https://github.com/Leonxlnx/earshot@7a7f7c5c70d4a763a1eca4b3666af7c77e313f97"` (o nome `earshot` no PyPI é de outro projeto). Os recursos de "escuta" (`describe`, `match`, `critique`) pedem o extra `listen` (~1,1 GB de modelos); a crítica pelo Gemini só com chave e permissão do usuário.
| "sequência de e-mails", "e-mail de boas-vindas", "nutrição" | `email-sequence` |
| "e-mail frio", "prospecção" | `cold-email` |
| "anúncios", "Google Ads/Meta Ads", "tráfego pago" | `paid-ads`; só os textos/criativos: `ad-creative` |
| "auditoria de SEO", "por que não ranqueio" | `seo-audit` |
| "aparecer no ChatGPT/Perplexity", "AEO" | `aeo` |
| "SEO local", "Google Meu Negócio" | `local-seo-manager` |
| "página não converte", "CRO" | `page-cro` (formulário: `form-cro`; pop-up: `popup-cro`; cadastro: `signup-flow-cro`) |
| "teste A/B" | `ab-test-setup` |
| "precificação", "planos e preços" | `pricing-strategy` |
| "lançamento", "go-to-market" | `launch-strategy` |
| "posicionamento", "público-alvo/ICP" | `marketing-strategy-pmm` |
| "concorrentes", "página X vs Y" | `competitor-alternatives` |
| "ideias de marketing" | `marketing-ideas` |
| "landing page" | `landing` |
| "nome para a empresa/produto" | `business-name-fit` |
| "manual da marca", "tom de voz" | `brand-guidelines` |
| "ROI da campanha", "atribuição" | `campaign-analytics` |
| "GA4", "Tag Manager", "rastreamento" | `analytics-tracking` |
