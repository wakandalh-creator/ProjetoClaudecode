# Análise de Perfis Instagram — 2026-11-30

## Nota técnica sobre esta execução

Esta análise rodou em modo automático (scheduled task), direto no Passo 2 (Modo Análise) do Módulo 2, usando os 61 perfis `active: true` de `config/profiles.json`, processados em 13 lotes de ~5 perfis via sub-agentes paralelos (WebSearch + tentativa de WebFetch por perfil).

**Limitação de rede confirmada novamente nesta execução:** o `WebFetch` para `instagram.com` e para praticamente todos os agregadores de terceiros (creatordb.app, motionapp.com, theaireport.ai, blog.apify.com etc.) falhou em 100% das tentativas com erro de resolução de host (`getaddrinfo ENOTFOUND`) — esses domínios continuam fora do allowlist de rede do ambiente desta sessão (mesmo comportamento já registrado no relatório de 2026-11-23). A camada "secundária" prevista no módulo (WebFetch direto no perfil) não pôde ser usada em nenhum dos 61 perfis. Toda a coleta dependeu exclusivamente de `WebSearch`.

Resultado: para a maioria dos perfis (44 de 61), a busca não retornou nenhuma página, perfil, agregador de stats ou menção de terceiros especificamente ligada ao handle exato — contas pequenas/nicho, não indexadas, ou possível erro de grafia no handle. Para 17 perfis, o WebSearch encontrou algum sinal real (quase sempre via agregadores de stats de terceiros — CreatorDB, motionapp.com, The Handbook, Heepsy — ou cross-platform como Substack/mundodomarketing.com.br), mas quase nunca posts/hooks/CTAs literais do próprio Instagram. Vários desses agregadores avisam explicitamente que seus resumos de bio são "AI-assisted" (gerados por IA) e alguns têm números inconsistentes entre snapshots — tratados aqui como sinal fraco, nunca como fato confirmado.

**Nenhum dado foi inventado.** Onde não havia confirmação real, os campos ficam como "não identificado" / "não estimável" / array vazio, conforme a regra do módulo.

**Recomendação para o Lucas:** se dados mais confiáveis de Instagram forem necessários, considerar liberar `instagram.com` (e/ou agregadores como creatordb.app, motionapp.com) no allowlist de rede do ambiente, ou usar uma ferramenta/MCP dedicado de scraping de Instagram. Essa recomendação se repete do relatório anterior (2026-11-23) — a limitação de rede não foi resolvida entre as duas execuções.

---

## Visão Geral dos Perfis

| Perfil | Categoria | Formato Dominante | Engajamento | Hook / Sinal Principal |
|--------|-----------|-------------------|-------------|-------------------------|
| @charliehills | creator | reels (sinal CreatorDB) | não estimável | educador de IA prática, parceiro Zapier/ServiceNow (sinal cross-platform) |
| @yikC | creator | não identificado | não estimável | sem dados verificáveis |
| @eujoaotorresz | creator | não identificado | não estimável | sem dados verificáveis |
| @fabianocarvalhojr | founder | não identificado | não estimável | sem dados verificáveis |
| @rafa.grandi | marketing | não identificado | não estimável | sem dados verificáveis |
| @brusantanna.ai | ia | não identificado | não estimável | sem dados verificáveis |
| @vendedorglobal | negocio-digital | não identificado | não estimável | sem dados verificáveis |
| @oluizmain | creator | não identificado | não estimável | sem dados verificáveis |
| @nick_saraev | automacao | não identificado | alto (~697K, agregador, incerto) | garantia de reembolso 90 dias (Maker School) — sinal cross-platform |
| @nathanhodgson | ia | não identificado | médio/alto (~142,6K, handle com underscore, incerto) | sem hook real confirmado |
| @ai | ia | não identificado | não estimável | sem dados verificáveis (handle genérico demais) |
| @ana.gsoares | marketing | não identificado | não estimável | sem dados verificáveis |
| @chase.h.ai | ia | não identificado | não estimável (~228K–557K, fontes divergentes) | sem hook real confirmado |
| @leosoares.ia | ia | não identificado | não estimável | sem dados verificáveis |
| @gabriel.adamuchi | creator | não identificado | não estimável (sinal Twitter/X de 2022, descartado) | sem dados verificáveis |
| @viverdeia.ai | ia | não identificado | não estimável | sem dados verificáveis |
| @ninja.automacoes | automacao | não identificado | não estimável | sem dados verificáveis |
| @nikolassasso | creator | misto (sinal CreatorDB) | não estimável (~54K–206K, fonte terceira) | bio: "vídeos infinitos com IA" (não confirmado) |
| @eduardocavalcanti | founder | não identificado | baixo (Reach ~26K, Engagement 1,3% — fonte desatualizada, vínculo incerto) | sem dados verificáveis |
| @jonylan | creator | não identificado | não estimável (~626K combinado, fonte terceira) | bio: "ninja da internet desde 1994" (não confirmado) |
| @allesinisgalli | founder | não identificado | não estimável | bio: "AI & MARKETING / IA CLUB COMUNIDADE" (Heepsy) |
| @lonamkt | marketing | não identificado | não estimável | sem dados verificáveis |
| @gabrielbarbosa.oficial | creator | não identificado | não estimável | ambiguidade não resolvida com @gabigol (jogador) |
| @opensession.co | agencia | não identificado | não estimável | marca: interseção de Brand, UX & IA (Substack) |
| @leandroladeiran | marketing | não identificado | não estimável (>2M, fonte terceira; ambiguidade com "Leandro Ladeira" não resolvida) | marketing digital, produtos digitais, empreendedorismo |
| @christiantriad | creator | não identificado | não estimável | sem dados verificáveis |
| @oneyaraujo | creator | não identificado | não estimável | sem dados verificáveis |
| @geracaotechs | ia | não identificado | não estimável (~218,4K, fonte terceira) | ferramentas digitais/DIY (motionapp.com) |
| @amandadinizmkt | marketing | não identificado | não estimável | sem dados verificáveis |
| @human___academy | ia | não identificado | não estimável | sem dados verificáveis |
| @geiss11 | creator | não identificado | não estimável | sem dados verificáveis |
| @nelmoricalde | creator | não identificado | não estimável | sem dados verificáveis |
| @rodrigotadewald | marketing | não identificado | não estimável | sem dados verificáveis |
| @sujeitoprogramador | ia | não identificado | não estimável (apesar de ser referência conhecida BR) | sem dados verificáveis |
| @jonathan_kamargo | creator | não identificado | não estimável | sem dados verificáveis |
| @marianatorre.s | marketing | não identificado | não estimável | sem dados verificáveis |
| @marketerhub.ai | marketing | não identificado | não estimável | sem dados verificáveis |
| @marcelaluzzio | marketing | não identificado | não estimável | conteúdo de marketing/IA (match não confirmado, mundodomarketing.com.br) |
| @gestordeaudiencia | marketing | não identificado | não estimável | sem dados verificáveis |
| @sebintel | ia | reels/stories (sinal terceiro) | não estimável | bio: comunidade paga "AI Creator Lab" (não confirmado) |
| @avora.ai | agencia | não identificado | não estimável | sem dados verificáveis |
| @ogabrieeldias | creator | não identificado | não estimável | sem dados verificáveis |
| @rodrigobindes | founder | não identificado | não estimável | sem dados verificáveis |
| @franklim.gui | creator | não identificado | não estimável | sem dados verificáveis |
| @gabrielsamp.ai | ia | não identificado | não estimável | sem dados verificáveis |
| @maestrosdaia | ia | não identificado | não estimável | sem dados verificáveis |
| @brandsdecoded__ | marketing | não identificado | não estimável | sem dados verificáveis |
| @anatex | creator | não identificado | não estimável | sem dados verificáveis |
| @larissagomes.ia | ia | não identificado | não estimável | sem dados verificáveis |
| @thiagozaao | creator | não identificado | não estimável | sem dados verificáveis |
| @neuwebstudio | agencia | não identificado | não estimável | sem dados verificáveis |
| @laschuk | founder | não identificado | não estimável | sem dados verificáveis |
| @maestroptompts | ia | não identificado | não estimável | sem dados verificáveis |
| @faladantasmkt | marketing | não identificado | não estimável | possível ligação não confirmada com projeto "Fala Dantas" |
| @lindsay.ia | ia | reels (sinal terceiro) | médio (~40-45K, fonte terceira) | marca "AI Money Hub" — IA para ganhar dinheiro |
| @andrevictor.m | marketing | não identificado | não estimável | sem dados verificáveis |
| @drisiano | creator | não identificado | não estimável | sem dados verificáveis |
| @brun0gpt | ia | não identificado | não estimável | sem dados verificáveis |
| @maxcarrau.ia | ia | não identificado | não estimável | sem dados verificáveis |
| @noevarner | creator | não identificado | não estimável | educador/consultor de IA para negócios (não confirmado) |
| @yikchanltd | creator | não identificado | não estimável | sem dados verificáveis |

---

## Perfis com algum sinal real encontrado (detalhe)

> Todos os sinais abaixo vêm de agregadores de terceiros, cross-platform (LinkedIn/YouTube/Substack/The Handbook) ou snippets de busca — **nenhum foi confirmado lendo diretamente o Instagram**, por causa da restrição de rede desta sessão. Tratar como indícios fracos, não como dados de post reais.

### @charliehills (creator)
- Sinal: CreatorDB descreve como educador de IA prática, ativado via Reels/Stories, com tags de parceria `#zapierpartner` e ServiceNow.
- Sem hooks, CTA, tom de voz ou contagem de seguidores confirmados.

### @nick_saraev (automacao)
- Sinal: link do Instagram citado na descrição do YouTube; perfil CreatorDB estima ~697K seguidores (incerto); negócio "Maker School" (educação em automação com IA/n8n) com garantia de reembolso em 90 dias se o aluno não conseguir seu primeiro cliente pago; agência "LeftClick" (growth com IA); produto Gumroad "N8N Instagram Parasite System" atribuído a ele.
- Claims de clientes de alto perfil (ex. menções a marcas conhecidas) aparecem só em agregador e **não foram usados** por falta de confirmação.

### @nathanhodgson (ia)
- Sinal: motionapp.com lista um perfil "Nathan Hodgson" com ~142,6K seguidores no Instagram — mas sob o handle `@nathanhodgson_` (com underscore), diferente do handle exato pedido. Incerteza se é a mesma conta.

### @chase.h.ai (ia)
- Sinal: CreatorDB descreve como "educador de IA e no-code" / "consultor de IA baseado nos EUA". Dois snapshots do mesmo agregador (22/09 e 03/10/2026) têm números de seguidores divergentes (~228K vs. total combinado ~557K) — o site avisa que resumos de bio são "AI-assisted". Nenhuma frase/hook/CTA exata encontrada.

### @nikolassasso (creator)
- Sinal: CreatorDB cita a bio "vídeos infinitos com IA" e indica atividade principal no YouTube com Reels/Stories como formatos secundários no Instagram; gráfico de seguidores variando entre ~54K e ~206K ao longo do tempo (fonte terceira, não confirmada).

### @jonylan (creator)
- Sinal: CreatorDB cita a autodescrição "ninja da internet desde 1994" (com referência a um livro da USP de 1998) e ~626K seguidores combinados entre plataformas; temas: IA generativa aplicada a negócios, marketing digital, palestras corporativas.

### @eduardocavalcanti (founder)
- Sinal: The Handbook (banco de dados pago de influenciadores) lista um "Eduardo Cavalcanti" com Reach 25.996 e Engagement 1,3% no Instagram — dado desatualizado (última atualização 26/08/2025) e vínculo com este handle específico não confirmado.

### @allesinisgalli (founder)
- Sinal: Heepsy identifica a titular como Allessandra Sinisgalli, bio parcial "AI & MARKETING - IA CLUB COMUNIDADE", frequência de ~1,42 posts/semana.

### @opensession.co (agencia)
- Sinal: perfil no Substack (`substack.com/@opensession`) descreve a marca "Open Session" atuando na interseção de Brand, UX & IA — vínculo com o handle do Instagram não confirmado diretamente, apenas por nome/domínio compartilhado.

### @leandroladeiran (marketing)
- Sinal: CreatorDB estima >2M seguidores (maior plataforma do criador), público ~72% feminino e ~80% BR; temas: marketing digital, produtos digitais, empreendedorismo. **Ambiguidade não resolvida**: o handle pesquisado termina em "-N" e é textualmente distinto de "Leandro Ladeira" (influencer de marketing BR muito conhecido) — não foi possível confirmar nem descartar se são a mesma pessoa.

### @geracaotechs (ia)
- Sinal: motionapp.com lista ~218,4K seguidores, nicho "ferramentas digitais/DIY/simplificar tarefas do dia a dia", 7 colaborações de marca registradas.

### @marcelaluzzio (marketing)
- Sinal: página de palestrante "Marcela Lúzio" no site Mundo do Marketing — produtora de conteúdo desde 2019, migrou de vídeos sobre NFT para marketing de conteúdo orgânico com ferramentas de IA. Correspondência exata com o handle **não confirmada**.

### @sebintel (ia)
- Sinal: CreatorDB descreve "Sebintel" como marca de conteúdo de Sebastien Jefferies, alcance primário no YouTube e ativação via Reels/Stories no Instagram, bio com link para comunidade paga "AI Creator Lab", hashtag `#replitpartner`, temas de vídeo com IA e branding pessoal.

### @lindsay.ia (ia)
- Sinal: CreatorDB (resumo "AI-assisted") estima ~40-45K seguidores combinados e engajamento ~5,5%; CTA citada: comentar palavra-gatilho no post para receber guia por Direct; marca "AI Money Hub"; tema: guia de skills do Claude como lead magnet.

### @noevarner (creator)
- Sinal: CreatorDB e uma lista da Apify ("Top 100+ AI influencers to follow on Instagram 2026") descrevem como educador/consultor de IA para negócios, com presença ativa principalmente no Instagram e YouTube. Uma menção não confirmada cita "mais de 534 negócios atendidos" na bio — não verificável na fonte primária.

### @faladantasmkt (marketing)
- Sinal: matéria do Correio 24 Horas sobre o projeto "Fala Dantas" (Jéssica Dantas), que defende Reels como formato principal e roteiros baseados em empatia — vínculo com o handle exato **não confirmado** (só semelhança de nome).

### @gabrielbarbosa.oficial (creator)
- Possível ambiguidade de identidade: o handle oficial confirmado do jogador de futebol "Gabigol" em fontes terceiras é `@gabigol` (~11,2M seguidores), não `@gabrielbarbosa.oficial`. Não foi possível confirmar se o handle pesquisado é dele, de outra pessoa com o mesmo nome, ou de uma página de fã.

---

## Perfis Sugeridos pelo Sistema
N/A — `config/profiles.json` já tinha 61 perfis ativos; esta execução rodou direto no Modo Análise (Passo 2), sem passar pelo Modo Descoberta.

---

## Limitações de Dados

Limitação estrutural (afeta os 61 perfis): `WebFetch` para `instagram.com` e para os principais agregadores de terceiros (creatordb.app, motionapp.com, blog.apify.com, theaireport.ai) falhou em 100% das tentativas por restrição de rede desta sessão (`getaddrinfo ENOTFOUND`) — não é um bloqueio do Instagram em si, é a allowlist de rede do ambiente cloud. Toda a coleta dependeu só de `WebSearch`.

Perfis sem nenhum dado real/sinal localizado (44 de 61) — todos os campos ficaram "não identificado"/"não estimável"/array vazio, conforme a regra de nunca inventar dados:
@yikC, @eujoaotorresz, @fabianocarvalhojr, @rafa.grandi, @brusantanna.ai, @vendedorglobal, @oluizmain, @ai, @ana.gsoares, @leosoares.ia, @gabriel.adamuchi (sinal de 2022 em outra rede, descartado), @viverdeia.ai, @ninja.automacoes, @lonamkt, @christiantriad, @oneyaraujo, @amandadinizmkt, @human___academy, @geiss11, @nelmoricalde, @rodrigotadewald, @sujeitoprogramador, @jonathan_kamargo, @marianatorre.s, @marketerhub.ai, @gestordeaudiencia, @avora.ai, @ogabrieeldias, @rodrigobindes, @franklim.gui, @gabrielsamp.ai, @maestrosdaia, @brandsdecoded__, @anatex, @larissagomes.ia, @thiagozaao, @neuwebstudio, @laschuk, @maestroptompts, @andrevictor.m, @drisiano, @brun0gpt, @maxcarrau.ia, @yikchanltd, @chase.h.ai (só números divergentes de agregador, sem conteúdo real), @nathanhodgson (handle do sinal encontrado diverge por um underscore).

Perfis com sinal fraco/cross-platform (17, detalhados na seção acima), nenhum confirmado direto no Instagram: @charliehills, @nick_saraev, @nikolassasso, @jonylan, @eduardocavalcanti, @allesinisgalli, @opensession.co, @leandroladeiran, @geracaotechs, @marcelaluzzio, @sebintel, @lindsay.ia, @noevarner, @faladantasmkt, @gabrielbarbosa.oficial.

**Recomendação recorrente (já registrada em 2026-11-23, ainda não resolvida):** liberar `instagram.com` e os agregadores citados no allowlist de rede desta sessão, ou usar um MCP/ferramenta dedicada de scraping de Instagram, para que o próximo ciclo consiga extrair hooks, CTAs e estrutura reais em vez de depender só de WebSearch.
