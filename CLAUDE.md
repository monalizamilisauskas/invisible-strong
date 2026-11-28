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
   - meta descrição com até 160 caracteres;
   - endereço curto em inglês (handle);
   - "Diary question": mensagem final de acolhimento + pergunta ao leitor (sai do corpo do texto);
   - frase de destaque formatada como citação (`<blockquote>`);
   - conteúdo em HTML (`<p>` por parágrafo), para colar no botão `</>` do editor.
   - Data: a informada; se nenhuma, a data de hoje.
3. **Entrega um prompt completo para o Sidekick**, sem nenhum campo de exemplo, que cria o post no blog "Behind the Strength" com modelo de tema `diary`, visível. Entrega também o HTML do conteúdo à parte, como alternativa manual.
4. Lembra de conferir na barra lateral: Blog = Behind the Strength, Modelo = diary, Visível.
5. **E-mail para quem segue o diário:** entrega também um texto pronto para o **Shopify Email** (assunto, prévia, título, 2–3 frases do relato e botão "Read the entry" com o link do post), para enviar ao segmento de clientes com a tag `diary` (quem se inscreveu em "Follow the diary").
   - O e-mail é feito no app **Messaging** (antigo Shopify Email), a partir do modelo salvo **"Diary entry"** (Messaging → Criar mensagem → Seus modelos). O Sidekick **não consegue criar** uma mensagem nova, só editar a que estiver aberta, e trava com pedidos grandes. Por isso, entregue: (a) os campos que a dona da loja preenche à mão (Para = Diary followers, Assunto, Texto de prévia); (b) prompts curtos e separados para o Sidekick (um para o texto, outro para a imagem e o link do botão "Read the entry"); (c) lembrete de clicar em "Enviar teste" antes de "Enviar".

O Claude não tem acesso ao painel da Shopify: quem publica é o Sidekick, ou a dona da loja à mão, com o que o Claude prepara.

## Pendências

Ideias e tarefas combinadas para depois ficam em `docs/pendencias.md`. Consulte esse arquivo quando a dona da loja perguntar o que ficou pendente, e atualize-o quando algo for feito ou combinado.
