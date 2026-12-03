# Instruções para o Claude

- Converse com a dona da loja em **português**. O texto que o visitante vê no site é em **inglês**.
- Este repositório é o tema Shopify (Horizon). Blogs, posts, metacampos, menus, produtos e coleções ficam no **painel da Shopify**, não no código.
- **Sempre que alguma tarefa exigir uma ação no painel da Shopify**, entregue no fim da resposta um **prompt pronto para colar no Sidekick** (o assistente de IA da Shopify), dentro de um bloco de código. O prompt deve:
  - ser escrito em português, com os textos do site em inglês entre aspas;
  - listar cada passo com os valores exatos (nomes, handles, tipos, modelos de tema);
  - pedir que o Sidekick diga o que não conseguiu fazer e dê o caminho manual no painel.
- **Mudanças no tema:** a dona da loja autorizou o Claude a **abrir o pull request e fazer o merge na `main`** sozinho, publicando direto na loja. Ao terminar:
  1. rode o Theme Check e gere a prévia (capturas de tela);
  2. antes do merge, confira se a `main` recebeu commits do editor da Shopify nos mesmos arquivos (para não sobrescrever edições dela) — se houver conflito, pare e avise;
  3. abra o pull request, faça o merge e envie as capturas de tela, dizendo que já está no ar.
  Se ela não gostar de algo, corrija com um novo pull request e merge.

## Fluxo da série "Behind the Strength" (Diário Real)

A dona da loja envia o relato do dia **em português** (do jeito que sair, com ou sem data). O Claude faz o resto:

1. **Traduz para o inglês** com fidelidade ao tom pessoal e acolhedor, corrigindo apenas deslizes de digitação/gramática. Se houver dúvida de sentido, pergunta antes.
2. **Organiza o post** com:
   - título em inglês;
   - etiqueta do dia (tag), ex.: `Low-spoon day`, `A gentle day`, `Flare day`, `Small win`;
   - resumo (1–2 frases que dão vontade de ler);
   - **título SEO** (o que aparece no Google, até ~60 caracteres, sem "| Invisible Strong", porque o tema já acrescenta) começando pelas palavras que as pessoas pesquisam (ex.: "Fibromyalgia Fatigue: …", "Fibro Fog …"); o título do post continua o do diário;
   - meta descrição com até 160 caracteres, com a palavra "fibromyalgia";
   - endereço curto em inglês (handle);
   - "Diary question": mensagem final de acolhimento + pergunta ao leitor (sai do corpo do texto);
   - frase de destaque formatada como citação (`<blockquote>`);
   - conteúdo em HTML (`<p>` por parágrafo), para colar no botão `</>` do editor.
   - Data: a informada; se nenhuma, a data de hoje.
3. **Entrega UM ÚNICO prompt completo para o Sidekick** (nunca em pedaços), sem nenhum campo de exemplo, que cria o post no blog "Behind the Strength" com modelo de tema `diary`, visível, com **autor "Monalisa Ferreira"** (sempre), e já inclui todos os metacampos (`custom.diary_question`, `custom.diary_ps`, `custom.diary_products`). O que o Sidekick não conseguir salvar, ele mesmo informa no fim, com o caminho manual. Entrega também o HTML do conteúdo à parte, como alternativa manual.
4. Lembra de conferir na barra lateral: Blog = Behind the Strength, Modelo = diary, Visível.
5. **E-mail para quem segue o diário:** entrega também um texto pronto para o **Shopify Email** (assunto, prévia, título, 2–3 frases do relato e botão "Read the entry" com o link do post), para enviar ao segmento de clientes com a tag `diary` (quem se inscreveu em "Follow the diary").
   - O e-mail é feito no app **Messaging** (antigo Shopify Email), a partir do modelo salvo **"Diary entry"** (Messaging → Criar mensagem → Seus modelos). O Sidekick **não consegue criar** uma mensagem nova, só editar a que estiver aberta, e trava com pedidos grandes. Por isso, entregue: (a) os campos que a dona da loja preenche à mão (Para = Diary followers, Assunto, Texto de prévia); (b) um único prompt curto para o Sidekick (texto, imagem e link do botão "Read the entry"); só dividir se ele travar; (c) lembrete de clicar em "Enviar teste" antes de "Enviar".
6. **Legenda para o Instagram** (@invisiblestrong, perfil "Invisible Strong | Fibromyalgia Gifts" — combinado em 30/11/2026): entrega também uma legenda pronta, em inglês, para divulgar o relato:
   - a **primeira frase** já traz "fibromyalgia" por extenso (é o que a busca do Instagram mais lê), ex.: "Fibromyalgia fatigue doesn't care about your plans…";
   - 2–4 frases do relato, no tom dele, + chamada "Full entry: link in bio";
   - 3–5 hashtags específicas no fim, ex.: `#fibromyalgia #fibromyalgiawarriors #chronicillness #spoonie #invisibleillness` (ajustar ao tema do dia, ex.: `#fibrofog`);
   - sugestão de **texto na tela** (1ª cena do Reel ou capa do carrossel) com "fibromyalgia" e de **texto alternativo** da imagem (Configurações avançadas → Acessibilidade);
   - a mesma regra vale para qualquer outro post do Instagram que o Claude preparar (produtos, datas comemorativas).
7. **"1 relato = 3 posts", sempre com imagem** (combinado em 03/12/2026): cada relato ou guia vira (a) post de lançamento no dia, (b) carrossel "trecho do diário" 2 dias depois, cortado no pico da tensão, e (c) post da pergunta 4 dias depois, mais Stories com figurinha de link. Nunca só texto em fundo liso: cada tela leva uma cena. Entregar textos de tela, cena sugerida por tela, legendas (Instagram e Facebook com link) e texto alternativo. Regras e direção de arte em `docs/redes-diario.md` (briefing para a aba de criativos).

**Fotos da dona da loja:** não usar a foto dela (nem de rosto, nem da selfie com o cordão de girassol) em anúncios, posts de redes sociais ou criativos, a não ser que ela peça (combinado em 29/11/2026).

O Claude não tem acesso ao painel da Shopify: quem publica é o Sidekick, ou a dona da loja à mão, com o que o Claude prepara.

## Produto novo (checklist — combinado em 29/11/2026)

Sempre que a dona da loja criar ou importar um produto (ex.: da ShineOn), o Claude pede a descrição e o custo do modelo na ShineOn (aba Description, variações com "Base cost" e aba Shipping) e entrega, num único prompt para o Sidekick:

1. **Abas da página do produto** — metacampos `custom.size_fit` ("Size & fit") e `custom.fabric_care` ("Fabric & care"), texto de várias linhas, em inglês, só com dados que a ShineOn confirma (não inventar medidas, composição, "hypoallergenic" etc.). Seguir o modelo dos produtos que já existem.
2. **Preço pela margem** — lucro = preço − custo da peça − frete ShineOn (US$ 6.31 + 4.95 por item adicional) − taxa (2,9% + US$ 0.30). Não confiar no "Profit" da ShineOn (não desconta frete nem taxa). O preço que vale é o da Shopify. Registrar custo e lucro em `docs/pendencias.md`.
3. **Tipo de produto** (Jewelry, Apparel ou Home & Cozy), **categoria padrão da Shopify** (ex.: Joias > Colares; Roupas > Blusas e regatas > Moletons; Canecas; Cobertores; Sacolas de compras; Chaveiros) e a tag `no-message-card` em tudo que não é colar.
4. **Google:** metacampo `mm-google-shopping.custom_product` = verdadeiro (produto personalizado, sem GTIN). Nunca inventar código de barras; o aviso "GTIN é recomendado" na Shopify pode ser ignorado.
5. Título, descrição, Tagline e SEO em inglês.
6. **Canais de vendas:** Loja virtual, Facebook & Instagram, Google & YouTube e Shop (o Package Protection fica fora de todos).
7. **Frete:** o produto precisa ficar no **Perfil geral** (Standard US$ 6.95, grátis acima de US$ 95). Se o app da ShineOn colocar o produto no perfil de frete dele, tirar de lá (senão a cliente paga dois fretes e aparecem tarifas "Priority", que o plano Free da ShineOn não cumpre).

**Kits de presente (app Shopify Bundles):** além do checklist acima, **cada peça do kit** (o colar, a caneca etc.) precisa estar no **Perfil geral** de frete — se uma peça ficar no perfil da ShineOn, a cliente paga dois fretes (aconteceu em 30/11/2026: US$ 12.94 em vez de US$ 6.95). Antes de divulgar um kit novo, pedir à dona da loja um **teste do checkout** com o kit no carrinho: deve aparecer **um frete só, US$ 6.95** (ou grátis a partir de US$ 95), sem opções "Priority"/"Express".

Depois que o Sidekick salvar, o Claude confere a página no site.

## Estratégia de marca (02/12/2026)

**Invisible Strong é marca guarda-chuva** para toda a comunidade de doenças invisíveis; a **fibromialgia é o primeiro nicho** (onde construir autoridade) e doenças crônicas/deficiências invisíveis são a expansão. Posicionamento emocional, não médico; produto nunca promete benefício de saúde; anúncios na Meta sem presumir a condição de saúde de quem vê. Detalhes (pilares, coleções, distribuição de conteúdo, plano de 90 dias) em `docs/estrategia-marca.md` — seguir esse documento em conteúdos, produtos, kits e anúncios.

## Calendário de datas comemorativas

As datas do ano (EUA), os prazos e as ideias de produto e banner ficam em `docs/calendario.md`. **Cerca de 8 semanas antes de cada data**, o Claude lembra a dona da loja e propõe produto, banner (slide da capa com "Show until") e posts. Atualizar o arquivo a cada ano.

## Pendências

Ideias e tarefas combinadas para depois ficam em `docs/pendencias.md`. Consulte esse arquivo quando a dona da loja perguntar o que ficou pendente, e atualize-o quando algo for feito ou combinado.
