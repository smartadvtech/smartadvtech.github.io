# smartadvtech.github.io

O site institucional e comercial da SmartADV (`smartadvtech.com.br`), em Astro, publicado pelo GitHub Pages. O
`README.md` diz onde mudar cada coisa e como o domínio aponta para o Pages.

@../smartadv/CONVENCOES.md

**Se o conteúdo deste arquivo não estiver no seu contexto** (o título "Convenções da SmartADV"), mas só esta linha
com `@`, o import não carregou. Leia-o inteiro em `../smartadv`, mesmo que a tarefa pareça não precisar dele, e comece
a resposta seguinte com "**O contexto central não carregou pelo import**" e o motivo provável (o `ARMADILHAS.md` do
`smartadv`, "Claude Code"). A revisão de PR no GitHub Actions roda sem o contexto central, de propósito, e não avisa.

## Onde este repositório se encaixa

- **Não depende dos outros repositórios** e não toca na AWS: é só conteúdo estático.
- **Do contexto central, só as `CONVENCOES.md` entram em toda sessão:** o resto é dos outros componentes. Quando a
  mudança tocar o domínio ou o workflow da revisão de PR, leia o `ARQUITETURA.md` e o `ARMADILHAS.md` em
  `../smartadv`, se ele estiver na máquina.
- **O domínio é o mesmo dos webhooks e do e-mail.** O site usa o domínio raiz e o `www`. O `webhooks.` é da API do
  chatbot (`smartadv-infra`), e o MX, o SPF e o DKIM são do e-mail.
- **O contato vira lead no WhatsApp:** o número em `src/config.ts` é o do atendimento comercial da SmartADV, não o de
  um escritório cliente.

## Estrutura

| Pasta | O que tem |
|---|---|
| `src/data/site.ts` | os textos das seções da home |
| `src/data/atendimento.ts` | os textos da página do Atendente Virtual (`/atendimento`), a página da campanha |
| `src/data/consultoria.ts` | os textos da página da consultoria (`/consultoria`), a campanha da organização do escritório |
| `src/data/avisos.ts` | os textos da página dos avisos ao cliente (`/avisos`), a campanha do golpe do falso advogado, fora do menu. Os avisos fazem parte do Atendente Virtual, e a página dele leva a esta |
| `src/config.ts` | e-mail, WhatsApp, IDs dos parceiros de anúncio, dados da empresa e `indexar` |
| `src/components/` | uma seção por componente; `Rastreamento` (consentimento e parceiros), `ConsentBanner` e `WhatsAppButton`. As seções só da página do Atendente Virtual ficam em `src/components/atendimento/`, as da consultoria, em `src/components/consultoria/`, e as dos avisos, em `src/components/avisos/`. O celular do hero (`atendimento/Celular.astro`) recebe a conversa, nos tipos de `src/lib/conversa.ts` |
| `src/pages/` | a página inicial, a do Atendente Virtual, a da consultoria, a dos avisos, a política de privacidade, a 404 e o `robots.txt` |
| `src/assets/` | os recortes do logo e as fotos da equipe |
| `public/videos/` | o vídeo da página do Atendente Virtual e o pôster dele; o preview do link da página é o `public/og-atendimento.png`, e o da dos avisos, o `public/og-avisos.png` |
| `scripts/recortar-logo.py` | gera os recortes, o favicon e o `og.jpg` a partir de `design/logo-original.jpeg` |

## Como trabalhar

- **Prévia:** `npm run build && npm run preview`, e capturas em 393 px (iPhone), 768 px (tablet) e 1440 px antes do
  PR.
- **Alinhamento:**
  - os títulos das seções e o texto do hero ficam centralizados no celular e no tablet, e à esquerda do desktop
    (`lg`) para cima. Seção nova usa o `Titulo.astro`, que já faz isso;
  - no celular (abaixo de `sm`), os botões do hero ficam empilhados, com a mesma largura, e a equipe numa coluna,
    centralizada;
  - a partir do tablet (`sm`), os botões ficam lado a lado, e a equipe em duas colunas (quatro no desktop), à esquerda;
  - listas e cartões de texto ficam à esquerda em qualquer largura.
- **Conferência:** Lighthouse com acessibilidade, boas práticas e SEO em 100, no site publicado. Na prévia local, o
  canonical aponta para o domínio.
- **Texto novo:** em português, no tom do resto do site, e só o que os sócios decidiram anunciar, pelo contexto do
  produto, que eles mantêm. A SmartADV é antes de tudo uma consultoria (organizar, ganhar escala e a transformação
  digital), e a tecnologia é o instrumento dela: a home e o menu põem a consultoria na frente. Ela fala com dois
  públicos, o escritório que já existe e quem vai abrir o seu. Para o segundo, ainda sem uma página nem um pacote
  próprio, o texto promete só o que a consultoria já entrega, e a porta é o diagnóstico gratuito. A mensalidade é o
  Atendente Virtual, com quatro funções: a consulta do processo, a IA das dúvidas recorrentes, os lembretes de
  audiência e perícia e o aviso de andamento novo. A IA é citada pelo nome só na página do Atendente Virtual, e ela e
  os avisos só são ligados com a autorização do escritório; o aviso de processo sem novidade é um adicional, orçado no
  diagnóstico. A implantação (a plataforma, a configuração e o treinamento) não é a mensalidade: é orçada no
  diagnóstico. O golpe do falso advogado aparece na página dos avisos e na do Atendente Virtual, sem a promessa de que
  os avisos o impedem: eles acostumam o cliente ao canal oficial do escritório.
- **Sem preço:** o site não mostra valores, nem no texto, nem nos dados estruturados (`offers`), nem na imagem de
  preview. O investimento é "definido no diagnóstico gratuito", conforme o tamanho do escritório, e o modelo vai em
  palavras: uma mensalidade fixa. Como entrar no repositório já é publicar, um valor também não entra em commit, PR
  ou comentário.
- **Página de campanha** (como a `/atendimento`): `campanha` no `Base`, a imagem de preview própria (`imagem`) e o
  `contato` da página.
  - **O cabeçalho depende de onde a pessoa veio:** quem chega de fora (o anúncio, o Instagram, a URL digitada) vê só o
    logo e o botão, sem o menu que leva para fora da página; quem chega navegando pelo site vê o menu, que não some no
    meio da navegação. Quem decide é um script no `<head>`, pelo `document.referrer`, antes da primeira pintura, e sem
    ele vale o cabeçalho de quem veio de fora. Na prévia, abrir a URL direto mostra o primeiro, e chegar pelo menu da
    home, o segundo: as capturas são dos dois.
  - **O `contato` é a mensagem, o assunto e o `rastrear`,** o rótulo do evento de lead (a página onde a pessoa clicou),
    para o lead chegar dizendo de onde veio. Todo botão de contato usa esse mesmo `contato`: os dois cabeçalhos e o
    botão flutuante do WhatsApp também. A origem da visita (o anúncio, a UTM) não é do rótulo: o Google e a Meta a
    guardam.
- **Animação:** sem fade de opacidade em texto. O Lighthouse mede o contraste no meio da animação e reprova; esconda com
  `visibility` até a vez do elemento e respeite o `prefers-reduced-motion`.
- **Vídeo:** hospedado no `public/`, num `<video>` com `preload="none"`, nunca um player de terceiros (YouTube,
  Instagram), que carregaria antes do consentimento. A transcrição fica embaixo e muda junto com o vídeo: ele não tem
  som, e ela é a alternativa em texto para quem não o vê (WCAG 2.2, critério 1.2.1).

## Armadilhas deste repositório

- **O repositório é público.** Nada de segredo, dado de cliente ou trecho do diagnóstico de um escritório: o deck
  comercial de onde vieram os textos é confidencial, e só as partes genéricas entram aqui.
- **O logo só existe em JPEG, com fundo navy.** Os recortes têm o navy transparente e só servem sobre o navy exato
  (`#021033`, `bg-navy-950`). Num fundo claro, ou com transparência no fundo (o `bg-navy-950/95` do cabeçalho, por
  exemplo), reaparece o contorno. Não redesenhe o logo nem monte uma versão horizontal: o cabeçalho usa só o símbolo.
- **Nada de terceiros antes do consentimento:** as fontes são do próprio site (`@fontsource`). Um script de parceiro
  entra no `Rastreamento.astro`, nunca direto numa página.
- **Entrar no repositório já é publicar,** mesmo o que o site não mostra. Os números de resultado (os do Molina &
  Molina) só entram em `src/data/site.ts` depois de confirmados e com a autorização para citá-lo; sem eles, a seção
  não aparece.
- **O domínio fica nas configurações do Pages, não num arquivo:** com a publicação pelo Actions, o GitHub ignora o
  `public/CNAME`.
- **O merge feito pelo GitHub (botão ou `gh`) leva o e-mail da conta de quem mergeia,** a menos que ela tenha "Keep my
  email addresses private". Num repositório público, confira o autor depois do merge (`git log origin/main
  --format=%ae`). Os commits feitos na máquina usam o e-mail privado do GitHub (`git config user.email` deste
  repositório).
