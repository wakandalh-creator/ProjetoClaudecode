# Análise de Perfis Instagram — 2026-12-28

## ⚠️ Limitação ambiental importante (leia antes do resto do relatório)

Nesta execução, `instagram.com` / `www.instagram.com` continuaram **bloqueados na camada de rede/proxy desta sessão** (erro `ENOTFOUND` em toda tentativa de WebFetch direto, confirmado de forma independente nos 13 lotes de pesquisa desta execução), não apenas protegidos pelo anti-bot do próprio Instagram como o módulo pressupõe. **Esta é a 3ª semana consecutiva com o mesmo problema** (já registrado em 2026-12-14 e 2026-12-21) e segue sem solução. A maioria dos agregadores terceiros usados como fallback (creatordb.app, thehandbook.com, hypeauditor.com, motionapp.com, imginn.com, reportei.com, heepsy.com, elev8or.io, blog.apify.com) também ficou fora de alcance para WebFetch direto — só os snippets que o próprio WebSearch extrai dessas páginas puderam ser usados.

Como resultado, a cobertura de dados reais de conteúdo (hooks, CTAs, tom de voz, engajamento verificável) ficou muito baixa para a grande maioria dos 61 perfis ativos. **Nenhum dado foi inventado**: onde a informação não pôde ser verificada, os campos foram deixados em branco/"indeterminado" e documentados em "Limitações de Dados".

**Ação recomendada (repetida pela 3ª semana, ainda pendente):** liberar `instagram.com` e `www.instagram.com` na allowlist de rede do ambiente (Settings → Environments) resolveria a maior parte desta limitação em execuções futuras. Como esta é uma rotina agendada sem usuário disponível para aprovar a mudança de rede em tempo real, a solicitação não pode ser feita automaticamente — precisa ser feita manualmente pelo Lucas.

---

## Visão Geral dos Perfis

| Perfil | Categoria | Formato Dominante | Engajamento | Hook/Contexto Padrão |
|--------|-----------|------------------|-------------|------------------------|
| @charliehills | creator | indeterminado | indeterminado | Não localizado nesta execução (fonte terceira genérica, sem posts) |
| @yikC | creator | indeterminado | indeterminado | Não localizado |
| @eujoaotorresz | creator | indeterminado | indeterminado | Não localizado (homônimos não relacionados) |
| @fabianocarvalhojr | founder | indeterminado | indeterminado | Não localizado |
| @rafa.grandi | marketing | indeterminado | indeterminado | Não localizado |
| @brusantanna.ai | ia | indeterminado | indeterminado | Não localizado |
| @vendedorglobal | negocio-digital | indeterminado | indeterminado | Não localizado |
| @oluizmain | creator | indeterminado | indeterminado | Não localizado |
| @nick_saraev | automacao | indeterminado | indeterminado | Agência de automação de IA ("LeftClick"/"Maker School"); CTA de garantia de 90 dias citado por fonte terceira, não confirmado |
| @nathanhodgson | ia | reels (não confirmado) | indeterminado | Tutoriais de IA; handle exato não confirmado entre fontes (@nathanhodgson_ / @nathanhodgson.ai); reels com views altas citados por agregador, não confirmado |
| @ai | ia | indeterminado | indeterminado | Não localizado (handle genérico, difícil de isolar em busca) |
| @ana.gsoares | marketing | indeterminado | indeterminado | Não localizado |
| @chase.h.ai | ia | indeterminado | indeterminado | ~250K seguidores citados por agregador (não confirmado) |
| @leosoares.ia | ia | indeterminado | indeterminado | Não localizado |
| @gabriel.adamuchi | creator | indeterminado | indeterminado | Não localizado |
| @viverdeia.ai | ia | indeterminado | indeterminado | Não localizado nesta execução |
| @ninja.automacoes | automacao | indeterminado | indeterminado | Não localizado |
| @nikolassasso | creator | reels/stories (secundário ao YouTube) | indeterminado | ~250K seguidores combinados, YouTube como canal principal (fonte terceira, não confirmado) |
| @eduardocavalcanti | founder | indeterminado | indeterminado | Possível correspondência não confirmada (categoria "Parents" em agregador, diverge da categoria informada) |
| @jonylan | creator | indeterminado | indeterminado | Não localizado (homônimos não relacionados) |
| @allesinisgalli | founder | indeterminado | indeterminado | Conta confirmada via agregador: "Allessandra Sinisgalli — AI & Marketing — IA Club Comunidade"; fragmento de legenda via mirror site (baixa confiabilidade) |
| @lonamkt | marketing | indeterminado | indeterminado | Não localizado |
| @gabrielbarbosa.oficial | creator | indeterminado | indeterminado | Não localizado (risco de confusão com @gabigol — não confirmado) |
| @opensession.co | agencia | indeterminado | indeterminado | Não localizado |
| @leandroladeiran | marketing | indeterminado | indeterminado | Possível correspondência não confirmada com "Leandro Ladeira" (VTSD); >2M seguidores citado por agregador |
| @christiantriad | creator | indeterminado | indeterminado | Não localizado |
| @oneyaraujo | creator | reels (não confirmado) | indeterminado | Possível correspondência não confirmada com "Oney Araújo"; >1,3M seguidores, foco em crescimento/monetização (fonte terceira) |
| @geracaotechs | ia | reels (não confirmado) | alto (não confirmado) | ~218K seguidores; 4 reels com 3,8M–5,5M views citados por agregador, sem texto/hook real |
| @amandadinizmkt | marketing | indeterminado | indeterminado | Não localizado |
| @human___academy | ia | indeterminado | indeterminado | Apenas site institucional (humanacademy.ai, "AI Video Creator") — não confirma conteúdo do IG |
| @geiss11 | creator | indeterminado | indeterminado | Não localizado |
| @nelmoricalde | creator | indeterminado | indeterminado | Não localizado |
| @rodrigotadewald | marketing | indeterminado | indeterminado | Não localizado |
| @sujeitoprogramador | ia | indeterminado | indeterminado | Não localizado nesta execução (site homônimo existe, não confirmado como o mesmo IG) |
| @jonathan_kamargo | creator | indeterminado | indeterminado | Não localizado (homônimo pesquisador de robótica, incompatível) |
| @marianatorre.s | marketing | indeterminado | indeterminado | Não localizado |
| @marketerhub.ai | marketing | indeterminado | indeterminado | Não localizado |
| @marcelaluzzio | marketing | indeterminado | indeterminado | Possível correspondência não confirmada ("Marcela Lúzio", grafia diferente) — produtora de conteúdo com IA |
| @gestordeaudiencia | marketing | indeterminado | indeterminado | Não localizado |
| @sebintel | ia | indeterminado | indeterminado | Não localizado |
| @avora.ai | agencia | indeterminado | indeterminado | Não localizado (confundido com startups "Avora" não relacionadas) |
| @ogabrieeldias | creator | indeterminado | indeterminado | Não localizado |
| @rodrigobindes | founder | indeterminado | indeterminado | Possível correspondência não confirmada: fundador da agência "Supersal" / Mentoria Ultra |
| @franklim.gui | creator | indeterminado | indeterminado | Não localizado |
| @gabrielsamp.ai | ia | indeterminado | indeterminado | Não localizado |
| @maestrosdaia | ia | indeterminado | indeterminado | Não localizado |
| @brandsdecoded__ | marketing | indeterminado | indeterminado | Não localizado |
| @anatex | creator | indeterminado (multiplataforma) | indeterminado | Possível correspondência não confirmada: "Ana Tex", ~626K seguidores, cursos de marketing/IA (fonte terceira) |
| @larissagomes.ia | ia | indeterminado | indeterminado | Não localizado |
| @thiagozaao | creator | indeterminado | indeterminado | Não localizado |
| @neuwebstudio | agencia | indeterminado | indeterminado | Não localizado |
| @laschuk | founder | indeterminado | indeterminado | Não localizado |
| @maestroptompts | ia | indeterminado | indeterminado | Não localizado |
| @faladantasmkt | marketing | indeterminado | indeterminado | Não localizado |
| @lindsay.ia | ia | indeterminado | médio (não confirmado) | "AI Money Hub"; possível CTA de comentar palavra-gatilho → DM (fonte terceira, ~44K seguidores) |
| @andrevictor.m | marketing | indeterminado | indeterminado | Não localizado |
| @drisiano | creator | indeterminado | indeterminado | Não localizado |
| @brun0gpt | ia | indeterminado | indeterminado | Não localizado |
| @maxcarrau.ia | ia | indeterminado | indeterminado | Não localizado |
| @noevarner | creator | reels/stories (não confirmado) | baixo-médio (não confirmado) | Educador/consultor de IA para negócios; ~106-107K seguidores, 1,8% engajamento citado por agregador |
| @yikchanltd | creator | indeterminado | indeterminado | Não localizado; relação com @yikC não confirmável |

---

## Perfis com algum contexto parcial coletado (sem conteúdo de post verificável)

Nenhum perfil teve, nesta execução, citações verbatim de posts reais, CTAs exatos de legenda ou exemplos confirmados de hook diretamente do feed (o bloqueio de `instagram.com` impediu leitura direta do perfil). Os itens abaixo tiveram pelo menos algum sinal de contexto (bio replicada por agregador, artigo de terceiros) — tudo **não verificado de forma independente**, por isso os campos qualitativos (hook_modelos, estrutura_tipica, cta_padrao, tom_adjetivos) ficaram vazios no detalhamento.

| Perfil | O que foi encontrado (não verificado) | Fonte |
|---|---|---|
| @nick_saraev | Cofundador de agência de automação com IA/n8n; programa "Maker School" com garantia de reembolso em 90 dias | agregadores terceiros (CreatorDB, Apify blog, usefulai.com) — seguidores combinados YouTube+Instagram divergentes entre fontes |
| @nathanhodgson | Tutoriais diários de IA (coding/design/automação); 4 reels em destaque com 4,5M/1,6M/1,1M/837K views | agregador terceiro (Motion) — handle exato não confirmado (@nathanhodgson_ vs @nathanhodgson.ai vs @nathanhodgson) |
| @chase.h.ai | ~250K seguidores; canal irmão no YouTube com ~183K inscritos | agregador terceiro (usefulai.com) — vínculo do handle não confirmado por fonte oficial |
| @nikolassasso | Brasileiro, nicho de educação/conteúdo, ~250K seguidores combinados; YouTube como canal principal, Reels/Stories secundários | agregador terceiro (creatordb.app) |
| @allesinisgalli | Conta existe e é de Allessandra Sinisgalli; foco "AI & Marketing — IA Club Comunidade"; fragmento isolado de legenda sobre "vida real além de marketing/IA" | página de analytics de terceiros (Heepsy) + mirror site (baixa confiabilidade) |
| @leandroladeiran | Possível vínculo com "Leandro Ladeira" (fundador da comunidade VTSD, marketing digital BR); >2M seguidores, público majoritariamente feminino (~72%) | agregador terceiro (CreatorDB) — identidade não confirmada |
| @oneyaraujo | Possível vínculo com "Oney Araújo"; >1,3M seguidores, foco em crescimento/monetização via Reels; produtos associados ("Código Viral®") | blog de marketing (reportei.com) + listagens Hotmart |
| @geracaotechs | Nicho de ferramentas/plataformas digitais e DIY; ~218K seguidores; 4 reels com 3,8M–5,5M views | agregador terceiro (motionapp.com) |
| @marcelaluzzio | Possível vínculo não confirmado (grafia "Luzio" vs "Luzzio"): produtora de conteúdo trabalhando com IA desde 2019, migrou de NFT/lives para conteúdo orgânico | matéria de terceiros (mundodomarketing.com.br) |
| @rodrigobindes | Possível vínculo não confirmado: "Rodrigo Bindes", fundador da agência Supersal (marketing para restaurantes) e cofundador da Mentoria Ultra | agregador terceiro (reportei.com) — handle de Instagram não citado na fonte |
| @anatex | Possível vínculo não confirmado: "Ana Tex", referência em marketing digital/IA, cursos ("Meu Negócio com IA", "InstaNegócios"); ~626K seguidores, alegação de "+40 mil alunos" e "receita +R$30mi" | fonte terceira única (reportei.com), não confirmada por segunda fonte |
| @lindsay.ia | "AI Money Hub"; possível padrão de CTA "comentar palavra-gatilho → DM automático"; ~44K seguidores; engajamento citado de 5,5% (vs. mediana de categoria 1,5%) | agregador terceiro (creatordb.app) — duas páginas do mesmo agregador divergem entre si |
| @noevarner | Educador/consultor de IA aplicada a negócios; claim de bio "+534 empresas atendidas"; ~106-107K seguidores; engajamento citado de 1,8% (vs. mediana 1,5%) | agregadores terceiros (CreatorDB, Elev8or) — handle exato (@noevarner vs @noevarner.ai) não confirmado |

Nenhum destes teve hook_modelos, cta_padrao, tom_adjetivos ou tamanho médio de post confirmados com exemplos reais — os campos qualitativos de conteúdo foram deixados em branco para não inventar dados, conforme a regra do módulo.

---

## Perfis Sugeridos pelo Sistema
Não aplicável nesta execução — `config/profiles.json` já tinha 61 perfis ativos (Modo Análise, não Modo Descoberta — Passo 2 executado diretamente, conforme instrução).

---

## Limitações de Dados

**Causa raiz principal (afeta todos os 61 perfis):** `instagram.com`/`www.instagram.com` bloqueados na rede/proxy desta sessão (`ENOTFOUND` em todo WebFetch direto) — **3ª semana consecutiva** com o mesmo problema (já relatado em 2026-12-14 e 2026-12-21), ainda não resolvido. Confirmado de forma independente em todos os 13 lotes de pesquisa desta execução. Agregadores terceiros usados como fallback (creatordb.app, thehandbook.com, hypeauditor.com, motionapp.com, imginn.com, reportei.com, heepsy.com, elev8or.io, blog.apify.com) também ficaram fora de alcance para WebFetch direto — apenas snippets indexados pelo próprio WebSearch puderam ser usados.

Perfis sem nenhum dado real coletado nesta execução (não localizados em nenhuma busca, apesar de múltiplas variações de query — handle exato, nome provável, cruzamento com fontes externas):
@charliehills, @yikC, @eujoaotorresz, @fabianocarvalhojr, @rafa.grandi, @brusantanna.ai, @vendedorglobal, @oluizmain, @ai, @ana.gsoares, @leosoares.ia, @gabriel.adamuchi, @viverdeia.ai, @ninja.automacoes, @eduardocavalcanti, @jonylan, @lonamkt, @gabrielbarbosa.oficial, @opensession.co, @christiantriad, @amandadinizmkt, @human___academy, @geiss11, @nelmoricalde, @rodrigotadewald, @sujeitoprogramador, @jonathan_kamargo, @marianatorre.s, @marketerhub.ai, @gestordeaudiencia, @sebintel, @avora.ai, @ogabrieeldias, @franklim.gui, @gabrielsamp.ai, @maestrosdaia, @brandsdecoded__, @larissagomes.ia, @thiagozaao, @neuwebstudio, @laschuk, @maestroptompts, @faladantasmkt, @andrevictor.m, @drisiano, @brun0gpt, @maxcarrau.ia, @yikchanltd.

Perfis com algum contexto parcial não verificado (ver tabela acima, sem hooks/CTA/tom confirmados):
@nick_saraev, @nathanhodgson, @chase.h.ai, @nikolassasso, @allesinisgalli, @leandroladeiran, @oneyaraujo, @geracaotechs, @marcelaluzzio, @rodrigobindes, @anatex, @lindsay.ia, @noevarner.

**Ação recomendada para o Lucas (repetida pela 3ª semana consecutiva):**
1. Liberar `instagram.com` e `www.instagram.com` na allowlist de rede do ambiente (Settings → Environments) para que execuções futuras deste monitor consigam fazer WebFetch direto nos perfis. Este é o maior ganho possível de qualidade de dados para este módulo.
2. Avaliar se vale a pena conectar um MCP/ferramenta dedicada de scraping de Instagram (ex.: via Apify) para elevar a qualidade dos dados coletados, já que o WebSearch sozinho indexa muito pouco conteúdo real de posts individuais do Instagram — a maioria dos 61 perfis é pequena/nicho e pouco indexada por buscadores.
3. Confirmar manualmente a grafia exata dos perfis não localizados — vários podem ter erro de digitação, ter trocado de handle, ou ser contas privadas/pequenas sem indexação pública.
4. Como o problema já persiste há 3 execuções semanais seguidas sem mudança, considerar se este módulo deve continuar rodando automaticamente no estado atual (baixíssimo retorno de dados reais) até a allowlist de rede ser ajustada.
