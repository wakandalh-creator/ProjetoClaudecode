# Análise de Perfis Instagram — 2026-12-07

## Nota técnica sobre esta execução

Esta análise rodou em modo automático (scheduled task), direto no Passo 2 (Modo Análise) do Módulo 2, usando os 61 perfis `active: true` de `config/profiles.json`, processados em 6 lotes (11/10/10/10/10/10) via sub-agentes paralelos (WebSearch + tentativa de WebFetch por perfil).

**Limitação de rede confirmada novamente nesta execução:** `WebFetch` para `instagram.com` falhou em 100% das tentativas (DNS não resolve / host fora do allowlist de rede desta sessão). Tentativas de WebFetch em agregadores de terceiros (creatordb.app, motionapp.com, theaireport.ai, favikon.com) também falharam na maioria dos casos (DNS bloqueado ou rate-limit da verificação de segurança). Toda a coleta dependeu quase exclusivamente de snippets retornados pelo próprio `WebSearch`. Esta limitação já havia sido registrada nos relatórios de 2026-11-23 e 2026-11-30 e permanece sem solução.

Resultado desta execução: para a maioria dos perfis (**54 de 61**), nenhuma busca retornou conteúdo específico e confirmado associado ao handle exato — contas pequenas/de nicho não indexadas, ou nomes comuns demais para diferenciar na busca. Para **7 perfis**, o WebSearch encontrou algum sinal real atribuível ao handle exato (quase sempre via agregadores de stats de terceiros — CreatorDB, motionapp.com, Heepsy — nunca o Instagram em si). Um conjunto adicional de **7 perfis** teve sinal aparente descartado explicitamente por ambiguidade não resolvida (grafia de handle diferente da pedida, ou pessoa homônima sem confirmação) — esses casos foram tratados como "não confirmado" e não entraram no relatório como fato, seguindo a regra do módulo de nunca inventar dados.

**Nenhum dado foi inventado.** Onde não havia confirmação real, os campos ficam como "não identificado" / "não estimável" / array vazio.

**Recomendação para o Lucas (recorrente desde 2026-11-23, ainda não resolvida):** se dados mais confiáveis de Instagram forem necessários — hooks, CTAs e estrutura reais de post, em vez de sinais indiretos de agregadores —, considerar liberar `instagram.com` (e/ou agregadores como creatordb.app, motionapp.com, heepsy.com) no allowlist de rede do ambiente, ou usar uma ferramenta/MCP dedicado de scraping de Instagram.

---

## Visão Geral dos Perfis

| Perfil | Categoria | Formato Dominante | Engajamento | Sinal Principal |
|--------|-----------|-------------------|-------------|------------------|
| @charliehills | creator | não identificado (conteúdo documentado é majoritariamente LinkedIn) | não estimável | growth creator / co-fundador do produto Vislo (infográficos com IA) — sinal cross-platform |
| @yikC | creator | não identificado | não estimável | sem dados verificáveis |
| @eujoaotorresz | creator | não identificado | não estimável | sem dados verificáveis |
| @fabianocarvalhojr | founder | não identificado | não estimável | sem dados verificáveis |
| @rafa.grandi | marketing | não identificado | não estimável | sem dados verificáveis |
| @brusantanna.ai | ia | não identificado | não estimável | sem dados verificáveis |
| @vendedorglobal | negocio-digital | não identificado | não estimável | sem dados verificáveis |
| @oluizmain | creator | não identificado | não estimável | sem dados verificáveis |
| @nick_saraev | automacao | não identificado | não estimável | conta confirmada via link cruzado do YouTube; fundador do Maker School e da agência LeftClick |
| @nathanhodgson | ia | não identificado | não estimável (sinal sob handle divergente @nathanhodgson_/.ai, não confirmado) | tutoriais de ferramentas de IA — sinal não confirmado para o handle exato |
| @ai | ia | não identificado | não estimável | handle genérico demais, sem dados verificáveis |
| @ana.gsoares | marketing | não identificado | não estimável | sem dados verificáveis |
| @chase.h.ai | ia | não identificado | não estimável (números divergentes de agregador) | IA/no-code/automação com n8n/agentes — agência chaseai.io |
| @leosoares.ia | ia | não identificado | não estimável | sem dados verificáveis |
| @gabriel.adamuchi | creator | não identificado | não estimável | sem dados verificáveis |
| @viverdeia.ai | ia | não identificado | não estimável | sem dados verificáveis |
| @ninja.automacoes | automacao | não identificado | não estimável | sem dados verificáveis |
| @nikolassasso | creator | vídeo/reels (sinal terceiro) | não estimável (atividade "diminuiu consideravelmente" em 2026, segundo agregador) | bio "vídeos infinitos com IA" + método "sem aparecer" |
| @eduardocavalcanti | founder | não identificado | não estimável (fonte classifica como "influencer", contradiz categoria "founder") | sinal descartado por inconsistência/ambiguidade |
| @jonylan | creator | não identificado | não estimável | sem dados verificáveis (perfil com menos sinal de todos) |
| @allesinisgalli | founder | não identificado | não estimável | bio "AI & MARKETING / IA CLUB COMUNIDADE" (Heepsy) |
| @lonamkt | marketing | não identificado | não estimável | sem dados verificáveis |
| @gabrielbarbosa.oficial | creator | não identificado | não estimável | ambiguidade não resolvida com @gabigol (handle real do jogador) |
| @opensession.co | agencia | não identificado | não estimável | sem dados verificáveis nesta execução |
| @leandroladeiran | marketing | não identificado | não estimável (>2M, fonte terceira; ambiguidade com "Leandro Ladeira" não resolvida) | marketing digital, renda online, empreendedorismo |
| @christiantriad | creator | não identificado | não estimável | sem dados verificáveis |
| @oneyaraujo | creator | não identificado | não estimável | sem dados verificáveis |
| @geracaotechs | ia | não identificado | não estimável (~218,4K, fonte terceira) | ferramentas digitais/DIY (motionapp.com) |
| @amandadinizmkt | marketing | não identificado | não estimável | sem dados verificáveis |
| @human___academy | ia | não identificado | não estimável | sem dados verificáveis |
| @geiss11 | creator | não identificado | não estimável | sem dados verificáveis |
| @nelmoricalde | creator | não identificado | não estimável | sem dados verificáveis |
| @rodrigotadewald | marketing | não identificado | não estimável | sem dados verificáveis |
| @sujeitoprogramador | ia | não identificado | não estimável | sem dados verificáveis (apesar de ser referência conhecida BR) |
| @jonathan_kamargo | creator | não identificado | não estimável | sem dados verificáveis |
| @marianatorre.s | marketing | não identificado | não estimável | sem dados verificáveis |
| @marketerhub.ai | marketing | não identificado | não estimável | sem dados verificáveis |
| @marcelaluzzio | marketing | não identificado | não estimável | sinal descartado (grafia "Marcela Lúzio" diferente, vínculo não confirmado) |
| @gestordeaudiencia | marketing | não identificado | não estimável | sem dados verificáveis |
| @sebintel | ia | não identificado | não estimável | sem dados verificáveis nesta execução |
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
| @faladantasmkt | marketing | não identificado | não estimável | sem dados verificáveis |
| @lindsay.ia | ia | não identificado | não estimável | sinal descartado (grafia @lindsay.ai/@lindsayai divergente, não confirmado) |
| @andrevictor.m | marketing | não identificado | não estimável | sem dados verificáveis |
| @drisiano | creator | não identificado | não estimável | sem dados verificáveis |
| @brun0gpt | ia | não identificado | não estimável | sem dados verificáveis |
| @maxcarrau.ia | ia | não identificado | não estimável | sem dados verificáveis |
| @noevarner | creator | não identificado | não estimável | sinal descartado (grafia @noevarner.ai divergente, não confirmado) |
| @yikchanltd | creator | não identificado | não estimável | sem dados verificáveis (tratado como distinto de @yikC, não confirmado) |

---

## Perfis com algum sinal real encontrado (detalhe)

> Todos os sinais abaixo vêm de agregadores de terceiros, cross-platform (YouTube/LinkedIn) ou títulos de página de busca — **nenhum foi confirmado lendo diretamente o Instagram**, por causa da restrição de rede desta sessão. Tratar como indícios fracos, não como dados de post reais.

### @charliehills (creator)
- Sinal: múltiplas fontes (CreatorDB, Favikon, theaireport.ai) descrevem Charlie Hills como creator de crescimento acelerado e co-fundador do produto Vislo (infográficos gerados com IA), mas o conteúdo documentado (regra de hook de 6-8 palavras, frase de virada no Substack) é especificamente sobre **LinkedIn**, não confirmado como prática no Instagram.
- Sem hooks, CTA, tom de voz ou engajamento confirmados no Instagram propriamente.

### @nick_saraev (automacao)
- Sinal: existência da conta confirmada indiretamente (link para instagram.com/nick_saraev nas descrições do YouTube dele); fundador do "Maker School" (educação em automação com IA/n8n) e da agência "LeftClick" (growth com IA).
- Fonte (iqfluence.io) cita total combinado "bem acima de 1 milhão" entre YouTube+Instagram, sem número específico isolado do Instagram — não usado como engajamento.
- Nenhum post, hook ou CTA real do Instagram foi acessado (WebFetch bloqueado).

### @chase.h.ai (ia)
- Sinal: CreatorDB descreve como educador de IA/no-code, consultor com agência própria (chaseai.io), temas: automação com n8n, agentes de IA, RAG. Menção (não literal) de CTA via DM com a palavra "Ready" para aplicar a mentoria 1:1.
- Números de seguidores divergentes entre snapshots do mesmo agregador (~228K vs. ~557K combinado) — tratado como não confiável.

### @nikolassasso (creator)
- Sinal: CreatorDB cita a bio "vídeos infinitos com IA" e o método "sem aparecer" para vender produtos digitais; atividade no Instagram "diminuiu consideravelmente" em 2026 segundo a mesma fonte, sem números concretos.

### @allesinisgalli (founder)
- Sinal: título de página da Heepsy identifica a titular como Allessandra Sinisgalli, bio "AI & MARKETING - IA CLUB COMUNIDADE" — sem seguidores, engajamento ou posts confirmados.

### @leandroladeiran (marketing)
- Sinal: CreatorDB estima >2M seguidores no Instagram (maior plataforma), temas: marketing digital, renda online, empreendedorismo. **Ambiguidade não resolvida**: nome muito parecido com "Leandro Ladeira" (influencer de marketing BR conhecido, método "Venda Todo Santo Dia") — handle/grafia diferente, não confirmado se é a mesma pessoa.

### @geracaotechs (ia)
- Sinal: motionapp.com (snippet de busca, página não acessível diretamente) lista ~218,4K seguidores, foco em ferramentas/plataformas digitais, recomendações de apps/sites, design e produtividade no dia a dia.

---

## Sinais descartados por ambiguidade (não usados como fato)

Nestes casos, a busca encontrou algo com grafia ou identidade **divergente** do handle exato pedido — por regra do módulo, não foram tratados como dado real do perfil:
- **@nathanhodgson** — sinal (~142,6K seguidores, parcerias de marca) está sob os handles `@nathanhodgson_` e `@nathanhodgson.ai`, não o handle exato sem sufixo.
- **@eduardocavalcanti** — único dado (The Handbook) descreve a pessoa como "influencer", contradizendo a categoria "founder" do perfil; vínculo não confirmado.
- **@marcelaluzzio** — página sobre "Marcela Lúzio" (grafia diferente), sem handle de Instagram citado.
- **@gabrielbarbosa.oficial** — todo o sinal encontrado é sobre @gabigol (handle real e confirmado do jogador Gabriel Barbosa), handle textualmente diferente do pedido.
- **@lindsay.ia** — sinal (CreatorDB, ~40-45K seguidores, marca "AI Money Hub") está sob `@lindsay.ai`/`@lindsayai`, grafia divergente.
- **@noevarner** — sinal (CreatorDB + lista Apify de "Top AI influencers") está sob `@noevarner.ai`/`Noevarner.Ai`, grafia divergente.
- **@yikchanltd** — sinais encontrados (@yk, fotógrafo de Singapura; "Yik Kit Chan" no LinkedIn) tratados como pessoas/contas distintas, sem confirmação de relação com este handle ou com @yikC.

---

## Perfis Sugeridos pelo Sistema
N/A — `config/profiles.json` já tinha 61 perfis ativos; esta execução rodou direto no Modo Análise (Passo 2), sem passar pelo Modo Descoberta.

---

## Limitações de Dados

**Limitação estrutural (afeta todos os 61 perfis):** `WebFetch` para `instagram.com` falhou em 100% das tentativas por restrição de rede desta sessão (DNS não resolve / host fora do allowlist). WebFetch em agregadores de terceiros (creatordb.app, motionapp.com, favikon.com, heepsy.com) também falhou na maioria das tentativas (DNS bloqueado ou rate-limit de verificação de segurança). Toda a coleta dependeu de snippets do `WebSearch`. Esta é uma limitação do allowlist de rede do ambiente, não um bloqueio do Instagram em si — recorrente desde 2026-11-23, ainda não resolvida.

**Perfis sem nenhum dado real/sinal localizado (54 de 61)** — todos os campos ficaram "não identificado"/"não estimável"/array vazio, conforme a regra de nunca inventar dados:
@yikC, @eujoaotorresz, @fabianocarvalhojr, @rafa.grandi, @brusantanna.ai, @vendedorglobal, @oluizmain, @ai, @ana.gsoares, @leosoares.ia, @gabriel.adamuchi, @viverdeia.ai, @ninja.automacoes, @jonylan, @lonamkt, @opensession.co, @christiantriad, @oneyaraujo, @amandadinizmkt, @human___academy, @geiss11, @nelmoricalde, @rodrigotadewald, @sujeitoprogramador, @jonathan_kamargo, @marianatorre.s, @marketerhub.ai, @gestordeaudiencia, @sebintel, @avora.ai, @ogabrieeldias, @rodrigobindes, @franklim.gui, @gabrielsamp.ai, @maestrosdaia, @brandsdecoded__, @anatex, @larissagomes.ia, @thiagozaao, @neuwebstudio, @laschuk, @maestroptompts, @faladantasmkt, @andrevictor.m, @drisiano, @brun0gpt, @maxcarrau.ia, @nathanhodgson (handle do sinal diverge), @eduardocavalcanti (sinal contraditório/descartado), @marcelaluzzio (grafia diferente), @gabrielbarbosa.oficial (ambiguidade com @gabigol), @lindsay.ia (grafia diferente), @noevarner (grafia diferente), @yikchanltd (sem relação confirmada).

**Perfis com sinal fraco/cross-platform confirmado ao handle exato (7):** @charliehills, @nick_saraev, @chase.h.ai, @nikolassasso, @allesinisgalli, @leandroladeiran (ambiguidade de nome não resolvida), @geracaotechs — nenhum confirmado direto no Instagram, detalhados na seção acima.

**Recomendação recorrente (já registrada em 2026-11-23 e 2026-11-30, ainda não resolvida):** liberar `instagram.com` e os agregadores citados no allowlist de rede desta sessão, ou usar um MCP/ferramenta dedicado de scraping de Instagram, para que o próximo ciclo consiga extrair hooks, CTAs e estrutura reais em vez de depender só de WebSearch.
