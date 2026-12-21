# Análise de Perfis Instagram — 2026-12-21

## ⚠️ Limitação ambiental importante (leia antes do resto do relatório)

Nesta execução, `instagram.com` / `www.instagram.com` continuaram **bloqueados na camada de rede/proxy desta sessão** (erro `ENOTFOUND` em toda tentativa de WebFetch direto), não apenas protegidos pelo anti-bot do próprio Instagram como o módulo pressupõe. Isso é o **mesmo problema já registrado no relatório de 2026-12-14** e segue sem solução — confirmado novamente, de forma independente, pelos 7 lotes de pesquisa desta execução. A maioria dos agregadores terceiros usados como fallback (creatordb.app, favikon.com, heepsy.com, motionapp.com) também ficou fora de alcance para WebFetch direto; só os snippets que o próprio WebSearch extrai dessas páginas puderam ser usados.

Como resultado, a cobertura de dados reais de conteúdo (hooks, CTAs, tom de voz, engajamento verificável) ficou baixa para a grande maioria dos 61 perfis ativos — em muitos casos mais baixa até do que na execução anterior (possível variação de indexação do WebSearch, não uma mudança real nos perfis). **Nenhum dado foi inventado**: onde a informação não pôde ser verificada, os campos foram deixados em branco/"indeterminado" e documentados em "Limitações de Dados".

**Ação recomendada (repetida da semana anterior, ainda pendente):** liberar `instagram.com` e `www.instagram.com` na allowlist de rede do ambiente (Settings → Environments) resolveria a maior parte desta limitação em execuções futuras. Como esta é uma rotina agendada sem usuário disponível para aprovar a mudança de rede em tempo real, a solicitação não foi repetida automaticamente nesta execução — precisa ser feita manualmente pelo Lucas.

---

## Visão Geral dos Perfis

| Perfil | Categoria | Formato Dominante | Engajamento | Hook/Contexto Padrão |
|--------|-----------|------------------|-------------|------------------------|
| @charliehills | creator | indeterminado | indeterminado | Educação prática de IA via tutoriais/"tool breakdowns" (fonte terceira); parcerias citadas via hashtags (zapierpartner/ServiceNow) |
| @yikC | creator | indeterminado | indeterminado | Não localizado |
| @eujoaotorresz | creator | indeterminado | indeterminado | Não localizado (handle parecido não confirmado: @eujoaorezende) |
| @fabianocarvalhojr | founder | indeterminado | indeterminado | Não localizado com confiança |
| @rafa.grandi | marketing | indeterminado | indeterminado | Não localizado (correspondência parcial não confirmada: "Rafa Brito") |
| @brusantanna.ai | ia | indeterminado | indeterminado | Não localizado |
| @vendedorglobal | negocio-digital | indeterminado | indeterminado | Não localizado |
| @oluizmain | creator | indeterminado | indeterminado | Não localizado |
| @nick_saraev | automacao | indeterminado | indeterminado | Agência de automação de IA / "Maker School"; CTA de garantia de 90 dias citado por fonte terceira |
| @nathanhodgson | ia | indeterminado | indeterminado | Tutoriais de IA (coding/design/automação); handle exato não confirmado entre fontes |
| @ai | ia | indeterminado | indeterminado | Não localizado (handle genérico) |
| @ana.gsoares | marketing | indeterminado | indeterminado | Não localizado |
| @chase.h.ai | ia | indeterminado | indeterminado | "Making AI Simple"; CTA DM "Ready" p/ mentoria (fonte terceira) |
| @leosoares.ia | ia | indeterminado | indeterminado | Não localizado |
| @gabriel.adamuchi | creator | indeterminado | indeterminado | Não localizado |
| @viverdeia.ai | ia | indeterminado | indeterminado | Empresa "Viver de IA" (fundador Rafael Milagre) — contexto institucional, sem posts confirmados |
| @ninja.automacoes | automacao | indeterminado | indeterminado | Não localizado |
| @nikolassasso | creator | indeterminado | indeterminado | Bio "vídeo gerado por IA" (fonte terceira, seguidores inconsistentes entre fontes) |
| @eduardocavalcanti | founder | indeterminado | indeterminado | Não localizado |
| @jonylan | creator | indeterminado | indeterminado | Não localizado |
| @allesinisgalli | founder | indeterminado | indeterminado | Conta confirmada via agregador: "AI & Marketing — IA Club Comunidade" |
| @lonamkt | marketing | indeterminado | indeterminado | Não localizado |
| @gabrielbarbosa.oficial | creator | indeterminado | indeterminado | Não localizado (risco de confusão com @gabigol — não confirmado) |
| @opensession.co | agencia | indeterminado | indeterminado | Não localizado |
| @leandroladeiran | marketing | indeterminado | indeterminado | Marketing digital/produtos digitais/empreendedorismo (fonte terceira; não confirmado se é o mesmo Leandro Ladeira referência em copywriting) |
| @christiantriad | creator | indeterminado | indeterminado | Não localizado |
| @oneyaraujo | creator | indeterminado | indeterminado | Não localizado |
| @geracaotechs | ia | reels (não confirmado diretamente) | indeterminado (reels citados com 3,8M–5,5M views por agregador, não verificado) | Plataformas/ferramentas digitais, recomendações de apps |
| @amandadinizmkt | marketing | indeterminado | indeterminado | Não localizado |
| @human___academy | ia | indeterminado | indeterminado | Não localizado |
| @geiss11 | creator | indeterminado | indeterminado | Não localizado |
| @nelmoricalde | creator | indeterminado | indeterminado | Não localizado |
| @rodrigotadewald | marketing | indeterminado | indeterminado | Não localizado |
| @sujeitoprogramador | ia | indeterminado | indeterminado | Não localizado nesta execução (notas do projeto citam grande audiência, não confirmado) |
| @jonathan_kamargo | creator | indeterminado | indeterminado | Não localizado |
| @marianatorre.s | marketing | indeterminado | indeterminado | Não localizado |
| @marketerhub.ai | marketing | indeterminado | indeterminado | Não localizado |
| @marcelaluzzio | marketing | indeterminado | indeterminado | Possível correspondência não confirmada ("Marcela Luzio", grafia diferente) — tema IA/tecnologia |
| @gestordeaudiencia | marketing | indeterminado | indeterminado | Não localizado |
| @sebintel | ia | indeterminado | indeterminado | Não localizado |
| @avora.ai | agencia | indeterminado | indeterminado | Não localizado |
| @ogabrieeldias | creator | indeterminado | indeterminado | Não localizado |
| @rodrigobindes | founder | indeterminado | indeterminado | Não localizado |
| @franklim.gui | creator | indeterminado | indeterminado | Não localizado |
| @gabrielsamp.ai | ia | indeterminado | indeterminado | Não localizado |
| @maestrosdaia | ia | indeterminado | indeterminado | Não localizado |
| @brandsdecoded__ | marketing | indeterminado | indeterminado | Não localizado |
| @anatex | creator | indeterminado | indeterminado | Não localizado |
| @larissagomes.ia | ia | indeterminado | indeterminado | Não localizado |
| @thiagozaao | creator | indeterminado | indeterminado | Não localizado |
| @neuwebstudio | agencia | indeterminado | indeterminado | Não localizado |
| @laschuk | founder | indeterminado | indeterminado | Não localizado |
| @maestroptompts | ia | indeterminado | indeterminado | Não localizado |
| @faladantasmkt | marketing | indeterminado | indeterminado | Não localizado |
| @lindsay.ia | ia | indeterminado | indeterminado | "AI Money Hub"; CTA de comentar palavra-chave p/ receber guia por DM (fonte terceira, ~40K seguidores não confirmado) |
| @andrevictor.m | marketing | indeterminado | indeterminado | Não localizado |
| @drisiano | creator | indeterminado | indeterminado | Não localizado |
| @brun0gpt | ia | indeterminado | indeterminado | Não localizado |
| @maxcarrau.ia | ia | indeterminado | indeterminado | Não localizado (lead não confirmado: LinkedIn "Maximo Carrano") |
| @noevarner | creator | indeterminado | médio (não confirmado) | Educação/consultoria de IA para negócios (fonte terceira) |
| @yikchanltd | creator | indeterminado | indeterminado | Não localizado |

---

## Perfis com algum contexto parcial coletado (sem conteúdo de post verificável)

Nenhum perfil teve, nesta execução, citações verbatim de posts reais, CTAs exatos de legenda ou exemplos confirmados de hook confirmados diretamente no feed (o bloqueio de `instagram.com` impediu leitura direta do perfil). Os itens abaixo tiveram pelo menos algum sinal de contexto (bio replicada por agregador, artigo/entrevista de terceiros) — tudo não verificado de forma independente, por isso os campos qualitativos (hook_modelos, estrutura_tipica, cta_padrao, tom_adjetivos) ficaram vazios no detalhamento por perfil.

| Perfil | O que foi encontrado (não verificado) | Fonte |
|---|---|---|
| @charliehills | Descrição: "educação prática de IA" via tutoriais e "tool breakdowns"; ativo principalmente em Reels/Stories; hashtags de parceria (#zapierpartner, ServiceNow) | agregador terceiro (CreatorDB) |
| @nick_saraev | Cofundador de agência de automação com IA; programa "Maker School" com garantia de reembolso em 90 dias se aluno não fechar o 1º cliente de IA; citação de entrevista sobre uso do Apify para scraping/outreach | agregadores terceiros (CreatorDB, Favikon, Buldrr — seguidores divergentes/não confiáveis) |
| @nathanhodgson | Bio citada: tutoriais diários de IA (coding, design, automação de negócios) | agregador terceiro (Motion) — handle exato não confirmado (variações @nathanhodgson_/@nathanhodgson.ai) |
| @chase.h.ai | Posicionamento "Making AI Simple"; CTA de DM "Ready" para aplicar a mentoria 1:1 | agregador terceiro (CreatorDB, que alerta que bios podem ser geradas por IA) |
| @viverdeia.ai | Empresa "Viver de IA", fundador Rafael Milagre, receita institucional de ~R$21mi em 6 meses, sócios incluindo Tallis Gomes/G4 Educação | matérias jornalísticas de terceiros sobre a empresa |
| @nikolassasso | Bio citada: "vídeos infinitos com IA"; possível desaceleração recente de atividade | agregador terceiro (CreatorDB — seguidores inconsistentes entre 54K e 206K) |
| @allesinisgalli | Conta existe e é de Allessandra Sinisgalli; foco "IA & Marketing — IA Club Comunidade" | página de analytics de terceiros (Heepsy) |
| @leandroladeiran | Nicho citado: marketing digital, produtos digitais, estratégias de renda online, empreendedorismo | agregador terceiro (CreatorDB) — não confirmado se é o mesmo Leandro Ladeira referência nacional em copywriting |
| @geracaotechs | Temas: plataformas/ferramentas digitais, recomendações de apps, design, produtividade; reels citados com 3,8M–5,5M de visualizações | agregador terceiro (Motion) |
| @marcelaluzzio | Possível correspondência (grafia "Luzio" vs "Luzzio", não confirmada): palestrante que produz conteúdo sobre tecnologia/IA, +1M de alcance mensal citado | matéria de terceiros (Mundo do Marketing) |
| @lindsay.ia | Tema "AI Money Hub" / ensino de monetização com ferramentas de IA (Claude); CTA de comentar palavra-chave para receber guia por DM; menção a "29 Claude skills" | agregador terceiro (creatordb.app) — ~40K seguidores não confirmado |
| @noevarner | Descrito como educador/consultor de IA para negócios; engajamento "mid-tier" citado; presença também no YouTube | agregador terceiro (creatordb.app) |

Nenhum destes teve hook_modelos, cta_padrao, tom_adjetivos ou tamanho médio de post confirmados com exemplos reais — os campos qualitativos de conteúdo foram deixados em branco para não inventar dados, conforme a regra do módulo.

---

## Perfis Sugeridos pelo Sistema
Não aplicável nesta execução — `config/profiles.json` já tinha 61 perfis ativos (Modo Análise, não Modo Descoberta).

---

## Limitações de Dados

**Causa raiz principal (afeta todos os 61 perfis):** `instagram.com`/`www.instagram.com` bloqueados na rede/proxy desta sessão (`ENOTFOUND` em todo WebFetch direto) — mesmo problema já relatado em 2026-12-14, ainda não resolvido. Confirmado de forma independente nos 7 lotes de pesquisa desta execução. Agregadores terceiros usados como fallback (creatordb.app, favikon.com, heepsy.com, motionapp.com) também ficaram fora de alcance para WebFetch direto — apenas snippets indexados pelo próprio WebSearch puderam ser usados.

Perfis sem nenhum dado real coletado nesta execução (não localizados em nenhuma busca, apesar de múltiplas variações de query — handle exato, nome provável, cruzamento com fontes externas):
@yikC, @eujoaotorresz, @fabianocarvalhojr, @rafa.grandi, @brusantanna.ai, @vendedorglobal, @oluizmain, @ai, @ana.gsoares, @leosoares.ia, @gabriel.adamuchi, @ninja.automacoes, @eduardocavalcanti, @jonylan, @lonamkt, @gabrielbarbosa.oficial, @opensession.co, @christiantriad, @oneyaraujo, @amandadinizmkt, @human___academy, @geiss11, @nelmoricalde, @rodrigotadewald, @sujeitoprogramador, @jonathan_kamargo, @marianatorre.s, @marketerhub.ai, @gestordeaudiencia, @sebintel, @avora.ai, @ogabrieeldias, @rodrigobindes, @franklim.gui, @gabrielsamp.ai, @maestrosdaia, @brandsdecoded__, @anatex, @larissagomes.ia, @thiagozaao, @neuwebstudio, @laschuk, @maestroptompts, @faladantasmkt, @andrevictor.m, @drisiano, @brun0gpt, @maxcarrau.ia, @yikchanltd.

Perfis com algum contexto parcial não verificado (ver tabela acima, sem hooks/CTA/tom confirmados):
@charliehills, @nick_saraev, @nathanhodgson, @chase.h.ai, @viverdeia.ai, @nikolassasso, @allesinisgalli, @leandroladeiran, @geracaotechs, @marcelaluzzio, @lindsay.ia, @noevarner.

**Ação recomendada para o Lucas (repetida da semana anterior):**
1. Liberar `instagram.com` e `www.instagram.com` na allowlist de rede do ambiente (Settings → Environments → Default) para que execuções futuras deste monitor consigam fazer WebFetch direto nos perfis.
2. Avaliar se vale a pena conectar um MCP/ferramenta dedicada de scraping de Instagram (ex.: via Apify, mencionado nos próprios resultados de busca sobre @nick_saraev) para elevar a qualidade dos dados coletados, já que o WebSearch sozinho indexa muito pouco conteúdo real de posts individuais do Instagram.
3. Confirmar manualmente a grafia exata dos perfis não localizados — vários podem ter erro de digitação ou ser contas muito pequenas/novas sem indexação pública.
