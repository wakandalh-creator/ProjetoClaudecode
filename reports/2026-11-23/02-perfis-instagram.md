# Análise de Perfis Instagram — 2026-11-23

## Nota técnica sobre esta execução

Esta análise rodou em modo automático (scheduled task), direto no Passo 2 (Modo Análise) do Módulo 2, usando os 61 perfis `active: true` de `config/profiles.json`, processados em 13 lotes de ~5 perfis via sub-agentes paralelos.

**Limitação de rede relevante:** nesta sessão, o `WebFetch` para `instagram.com` e para a maioria dos agregadores de terceiros (creatordb.app, heepsy.com, motionapp.com, reportei.com etc.) falhou em 100% das tentativas com erro de resolução de host (`ENOTFOUND`) — esses domínios estão fora do allowlist de rede do ambiente desta sessão. Isso significa que a camada "secundária" prevista no módulo (WebFetch direto no perfil para capturar bio/meta tags) **não pôde ser usada em nenhum dos 61 perfis**. Toda a coleta dependeu exclusivamente de `WebSearch`.

Resultado: para a grande maioria dos perfis (46 de 61), não há presença indexada publicamente pelo buscador disponível — são contas pequenas/nicho, não indexadas, ou o handle pode ter erro de grafia. Para 15 perfis, o WebSearch encontrou algum sinal real (via agregadores de estatísticas de terceiros, artigos ou o próprio posicionamento de marca do criador), mas quase nunca posts/hooks/CTAs literais do Instagram em si — a maior parte do sinal real encontrado vem de cross-platform (LinkedIn, Substack, YouTube) ou de agregadores não oficiais, cujos números frequentemente divergem entre si.

**Nenhum dado foi inventado.** Onde não havia confirmação real, os campos ficam como "não encontrado" / "não identificado" / "não estimável", conforme a regra do módulo.

**Recomendação para o Lucas:** se dados mais confiáveis de Instagram forem necessários, considerar liberar `instagram.com` (e/ou um agregador como creatordb.app) no allowlist de rede do ambiente, ou usar uma ferramenta/MCP dedicado de scraping de Instagram.

---

## Visão Geral dos Perfis

| Perfil | Categoria | Formato Dominante | Engajamento | Hook / Sinal Principal |
|--------|-----------|-------------------|-------------|-------------------------|
| @charliehills | creator | não identificado (sinal é cross-platform LinkedIn/Substack) | alto (LinkedIn, não confirmado no IG) | "Stop asking AI to write LinkedIn posts. Do this instead:" |
| @yikC | creator | não identificado | não estimável | sem dados verificáveis |
| @eujoaotorresz | creator | não identificado | não estimável | sem dados verificáveis |
| @fabianocarvalhojr | founder | não identificado | não estimável | sem dados verificáveis |
| @rafa.grandi | marketing | não identificado | não estimável | sem dados verificáveis |
| @brusantanna.ai | ia | não identificado | não estimável | sem dados verificáveis |
| @vendedorglobal | negocio-digital | não identificado | não estimável | sem dados verificáveis |
| @oluizmain | creator | não identificado | não estimável | sem dados verificáveis |
| @nick_saraev | automacao | reels | alto (sinal inconsistente, 4k–707k seguidores entre fontes) | mostra automação → pede comentário de palavra-chave → DM |
| @nathanhodgson | ia | não identificado (ambíguo) | não estimável (handle ambíguo entre fontes) | sem hook real confirmado |
| @ai | ia | não identificado | não estimável | sem dados verificáveis |
| @ana.gsoares | marketing | não identificado | não estimável | sem dados verificáveis |
| @chase.h.ai | ia | não identificado | alto (~221K–235K, fontes divergentes) | "DM 'Ready' to Apply For 1:1 Mentorship" |
| @leosoares.ia | ia | não identificado | não estimável | sem dados verificáveis |
| @gabriel.adamuchi | creator | não identificado | não estimável | sem dados verificáveis |
| @viverdeia.ai | ia | não identificado | não estimável | sem dados verificáveis |
| @ninja.automacoes | automacao | não identificado | não estimável | sem dados verificáveis |
| @nikolassasso | creator | não identificado | médio (sinal contraditório, ~250K combinado) | bio: "vídeos infinitos com IA" |
| @eduardocavalcanti | founder | não identificado | não estimável | sem dados verificáveis |
| @jonylan | creator | misto | médio (~626K combinado multi-plataforma) | IA, marketing, tecnologia, consultoria |
| @allesinisgalli | founder | não identificado | não estimável | bio: "AI & MARKETING / IA CLUB COMUNIDADE" |
| @lonamkt | marketing | não identificado | não estimável | sem dados verificáveis |
| @gabrielbarbosa.oficial | creator | não identificado | não estimável | sem dados verificáveis |
| @opensession.co | agencia | não identificado | não estimável | sem dados verificáveis |
| @leandroladeiran | marketing | não identificado | alto (1,8M–2M+, fontes divergentes; possível confusão com "Leandro Ladeira") | marketing digital, renda online, empreendedorismo |
| @christiantriad | creator | não identificado | não estimável | sem dados verificáveis |
| @oneyaraujo | creator | reels | alto (>1,3M seguidores) | viralização, crescimento via Reels, monetização |
| @geracaotechs | ia | reels | alto (~218K seguidores) | ferramentas de IA, tutoriais de tecnologia |
| @amandadinizmkt | marketing | não identificado | não estimável | sem dados verificáveis |
| @human___academy | ia | não identificado | não estimável | possível ligação não confirmada com marca "Human Academy" |
| @geiss11 | creator | não identificado | não estimável | sem dados verificáveis |
| @nelmoricalde | creator | não identificado | não estimável | sem dados verificáveis |
| @rodrigotadewald | marketing | não identificado | não estimável | sem dados verificáveis |
| @sujeitoprogramador | ia | não identificado | não estimável | sem dados verificáveis |
| @jonathan_kamargo | creator | não identificado | não estimável | sem dados verificáveis |
| @marianatorre.s | marketing | não identificado | não estimável | sem dados verificáveis |
| @marketerhub.ai | marketing | não identificado | não estimável | sem dados verificáveis |
| @marcelaluzzio | marketing | não identificado | não estimável | sem dados verificáveis |
| @gestordeaudiencia | marketing | não identificado | não estimável | sem dados verificáveis |
| @sebintel | ia | não identificado | não estimável | sem dados verificáveis |
| @avora.ai | agencia | não identificado | não estimável | marca: "maior ecossistema de educação em IA do Brasil" / Claude Academy |
| @ogabrieeldias | creator | não identificado | não estimável | sem dados verificáveis |
| @rodrigobindes | founder | não identificado | não estimável | bio profissional: fundador Supersal, cofundador Ultralize |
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
| @faladantasmkt | marketing | não identificado | não estimável | possível ligação não confirmada com blog "Fala Dantas" |
| @lindsay.ia | ia | não identificado | médio (~40-45K, fonte de terceiro) | marca "AI Money Hub" — renda com IA |
| @andrevictor.m | marketing | não identificado | não estimável | sem dados verificáveis |
| @drisiano | creator | não identificado | não estimável | sem dados verificáveis |
| @brun0gpt | ia | não identificado | não estimável | sem dados verificáveis |
| @maxcarrau.ia | ia | não identificado | não estimável | sem dados verificáveis |
| @noevarner | creator | não identificado | médio (~106,6K, fonte de terceiro) | IA para captação de clientes |
| @yikchanltd | creator | não identificado | não estimável (79K vs. 849 — fontes inconsistentes) | "Sifu Yik Chan - A.I., eCom, Business and Life Mentor" |

---

## Análise Detalhada — Perfis com algum sinal real encontrado

> Os demais 46 perfis não tiveram nenhum dado verificável encontrado (ver seção "Limitações de Dados"). Abaixo, apenas os 15 perfis onde o WebSearch trouxe algum sinal real, com o grau de confiança de cada dado.

### @charliehills
**Categoria:** creator
**Bio:** não encontrado via Instagram diretamente; agregadores (CreatorDB, Favikon) descrevem como "AI educator" baseado no Reino Unido.

**Hooks identificados (atribuídos a ele, mas majoritariamente de LinkedIn/Substack, não confirmados no Instagram):**
- Maioria errando — "Stop asking AI to write LinkedIn posts. Do this instead:" (frequência alta)
- Outro (hook numerado/curto) — "I have 200K+ LinkedIn followers. Here's the 9-step system behind it:" (frequência média)

**Estrutura típica (inferida cross-platform):** negação/contraste → lista numerada de passos → prompt de IA entre aspas → CTA para ferramenta própria ("Stanley").

**Tom de voz:** direto, didático, orientado a sistemas/passos, promocional.
**Frase característica:** "Viral posts aren't luck… they're engineered." (título de post no Substack)

**Engajamento:** alto — autodeclarado "200K+"/"230K+" seguidores no LinkedIn (uma fonte secundária não verificada cita 350K cross-platform). **Não confirmado especificamente para o Instagram.**

**Temas:** extração de "voz" via IA para gerar posts; sistema de 9 passos para crescer em IA/conteúdo; regras de hooks; ferramenta "Stanley"; skills open-source de produção de conteúdo (17 Claude Code skills).

**Limitação:** quase todo material verificável é de LinkedIn/Substack, não do Instagram — tratar `estrutura_tipica` e `formato_dominante` como inferência cross-platform.

---

### @chase.h.ai
**Categoria:** ia
**Bio:** "DM 'Ready' to Apply For 1:1 Mentorship" (citado por agregador de terceiros, não confirmado via acesso direto).

**CTA padrão:** "DM 'Ready' to Apply For 1:1 Mentorship"

**Engajamento:** alto — seguidores reportados entre ~221K e ~235K por diferentes agregadores (CreatorDB e outros), números não batem entre si.

**Temas:** ferramentas de IA no-code; automação com IA para negócios; Claude Code citado como uma das ferramentas ensinadas.

**Contexto:** perfil de Chase Hannegan ("Chase AI"), site próprio chaseai.io, programa de mentoria 1:1 paga (US$4.999, aplicação via DM).

**Limitação:** sem exemplos reais de hooks, estrutura de posts ou tom de voz além do CTA citado; contagem de seguidores de confiança moderada (fontes terceiras divergentes).

---

### @nick_saraev
**Categoria:** automacao
**Bio:** não encontrado diretamente; ligado ao "Maker School" e à agência "LeftClick" segundo terceiros.

**Estrutura típica (via análise de terceiros no Substack):** mostra ferramenta/automação de IA em ação → pede comentário de palavra-chave para receber material via DM → direciona pela bio para o Maker School. Formato de capa/abertura visualmente consistente entre vídeos (sem frase exata citada).

**Formato dominante:** reels (múltiplas fontes, inclusive título de análise "reel formula").

**Engajamento:** alto, mas com forte inconsistência entre fontes — entre ~360K e ~707K seguidores segundo diferentes agregadores; uma fonte citou apenas 4.046 em um "snapshot".

**Temas:** automação com IA (Claude Code, n8n, Make.com); agentes de IA; tutoriais longos gratuitos; comunidade paga "Maker School" (Skool).

**Limitação:** possível ambiguidade de handle (criador também citado como @nickautomates); números de seguidores contraditórios — tratar como estimativa não confiável.

---

### @nikolassasso
**Categoria:** creator
**Bio:** "vídeos infinitos com IA" (segundo CreatorDB, não verificado diretamente).

**Formato:** Reels/Stories citados por CreatorDB, sem evidência direta de posts.

**Engajamento:** médio — CreatorDB cita ~250 mil seguidores combinados (YouTube+Instagram) e engajamento de 12,3%, mas a mesma fonte diz que a atividade no Instagram "diminuiu bastante em 2026" e o YouTube está inativo há ~2 anos. Sinal contraditório.

**Temas:** copywriting, tráfego pago, list building, método "sem aparecer" para vender produtos digitais.

**Limitação:** única fonte é um agregador de terceiros com trechos possivelmente gerados automaticamente — confiabilidade baixa.

---

### @jonylan
**Categoria:** creator
**Formato dominante:** misto — ativo em Instagram, TikTok e YouTube, segundo CreatorDB.

**Engajamento:** médio — ~626 mil seguidores combinados (≈346K Instagram, ≈216K TikTok, ≈63K YouTube), engajamento de 7,3% (vs. mediana de categoria de 1,5%), segundo CreatorDB.

**Temas:** IA, estratégia de marketing, tecnologia, voltado a público profissional majoritariamente brasileiro; também atua com palestras, treinamento corporativo e consultoria.

**Limitação:** única fonte é agregador de terceiros (dados de 22/set/2026, podem estar desatualizados); nenhum post/hook/CTA real localizado.

---

### @allesinisgalli
**Categoria:** founder
**Bio:** "Allessandra Sinisgalli - AI & MARKETING - IA CLUB COMUNIDADE" (via Heepsy).

**Limitação:** apenas esse snippet de bio foi encontrado; um resultado secundário (imginn) menciona um post com "Co Creator: rafaelcfernandes_", sem conteúdo visível. Sem dados de seguidores, formato, tom ou temas.

---

### @leandroladeiran
**Categoria:** marketing
**Tom de voz (via CreatorDB):** acessível, bem-humorado, educativo.

**Engajamento:** alto — CreatorDB (08/10/2026) cita >2 milhões de seguidores, +39 mil em 30 dias, engajamento de 3,1%; fonte mais antiga (reportei.com) cita 1,8 milhão.

**Temas:** marketing digital, renda online/educação financeira, empreendedorismo (descrição genérica do agregador).

**⚠️ Atenção — possível confusão de identidade:** existe um marketeiro brasileiro muito conhecido, "Leandro Ladeira" (sem o "n" final, criador do método "Venda Todo Santo Dia"), que domina os resultados de busca. Não há confirmação de que "leandroladeiran" (com "n" extra) seja a mesma pessoa — tratados como entidades possivelmente distintas. **Recomenda-se verificar manualmente o handle em `config/profiles.json`.**

---

### @oneyaraujo
**Categoria:** creator
**Formato dominante:** reels (foco central, segundo fonte secundária).

**Engajamento:** alto — artigo de terceiros (reportei.com) afirma mais de 1,3 milhão de seguidores.

**Temas:** estratégias para viralizar no Instagram, crescimento via Reels, monetização de audiência.

**Contexto:** criador começou no YouTube ("Canal Ironia", comédia fitness, 100 mil inscritos já em 2013); vende os produtos "Código Viral" e "Mentoria Viral Pro".

**Limitação:** nenhuma frase/hook/CTA real extraída de posts específicos — apenas descrição geral de posicionamento.

---

### @geracaotechs
**Categoria:** ia
**Formato dominante:** reels (motionapp.com cita 4 coleções de reels com 5,5M/4,7M/4,7M/3,8M visualizações).

**Engajamento:** alto — motionapp.com reporta ~218,4 mil seguidores, 7 parcerias de marca (incl. HeyGen e OpusClip).

**Temas:** plataformas/ferramentas online, ferramentas de IA para vídeo, recursos gratuitos de design, tutoriais de tecnologia.

**Limitação:** fonte não reproduz textos literais de legendas, hooks ou CTAs; formato dominante do feed completo não confirmado.

---

### @avora.ai
**Categoria:** agencia
**Contexto de marca (via YouTube "@AvoraAI", não confirmado como mesmo handle do Instagram):** descreve-se como "o maior ecossistema de educação em IA do Brasil", com produto "Claude Academy" (claudeacademy.avoraai.io), +6 mil alunos ativos; fundadores com "7 anos construindo negócios digitais".

**Limitação:** nenhum post/reel/carrossel/hook/CTA de Instagram verificado — apenas posicionamento de marca indireto.

---

### @rodrigobindes
**Categoria:** founder
**Bio profissional (via reportei.com, não confirmado como o mesmo perfil do Instagram):** "Rodrigo Bindes", mentor de agências e expert em marketing para restaurantes; fundador da Supersal (2020, primeira agência de marketing digital especializada em restaurantes); cofundador, com Gui Cardoso, da Ultralize (2022, educação para donos de agência).

**Limitação:** nenhum conteúdo de Instagram (hooks, CTAs, tom, formato, engajamento) verificado — apenas biografia profissional de terceiros.

---

### @noevarner
**Categoria:** creator
**Engajamento:** médio — creatordb.app cita ~106.617 seguidores, engajamento de 1,8%, ~5,8 posts/semana (dados "de 22/09/2026").

**Temas:** ferramentas de IA para captação de clientes; escalar operações/receita com IA (conforme agregador).

**Limitação:** nenhum post, hook, CTA ou frase real encontrado — apenas estimativa de terceiro não verificada diretamente.

---

### @lindsay.ia
**Categoria:** ia
**Engajamento:** médio — agregadores (creatordb.app, OpenSponsorship) indicam ~40-45 mil seguidores (ex.: 44.524 segundo OpenSponsorship), faixa "micro creator".

**Temas:** ensinar pessoas não-técnicas a gerar renda com ferramentas de IA (marca "AI Money Hub", fundada por "Lindsay.Ai" segundo terceiros).

**Limitação:** nenhum post, hook, CTA ou frase real específica encontrado; dados de seguidores não oficiais, podem estar desatualizados.

---

### @yikchanltd
**Categoria:** creator
**Bio:** "Sifu Yik Chan - A.I., eCom, Business and Life Mentor" (via snapshot de busca).

**Engajamento:** não estimável com confiança — um snapshot indicou ~79K seguidores no Instagram; o perfil espelho no Threads mostrou apenas ~849 seguidores em outro snapshot. Números inconsistentes entre plataformas/datas.

**Temas:** A.I. aplicada a negócios; e-commerce/dropshipping; mentoria de negócio e "vida"; possível oferta de grupo pago de renda passiva.

**Contexto:** "Sifu Yik Chan", baseado em Hong Kong, fundador da YNC Academy. Trustpilot (yncacademy.com) mostra reviews mistas (elogios a treinamento gratuito vs. acusações de práticas duvidosas e possível pivô para jogos cripto "play-to-earn") — não verificado independentemente.

**Nota sobre possível duplicata:** nenhuma evidência encontrada de que @yikchanltd e @yikC (outro perfil monitorado) sejam a mesma pessoa/marca — parecem contas distintas e não relacionadas.

---

## Perfis Sugeridos pelo Sistema
<!-- não aplicável nesta execução: profiles.json já tinha 61 perfis ativos, modo Análise direto -->

Não aplicável — a lista de perfis já estava populada (modo Análise), não modo Descoberta.

---

## Limitações de Dados

**Limitação sistêmica (afeta todos os 61 perfis):** `WebFetch` para `instagram.com` e para a maioria dos agregadores de terceiros (creatordb.app, heepsy.com, motionapp.com, reportei.com) falhou com erro de rede (`ENOTFOUND` — host fora do allowlist desta sessão). Toda a coleta dependeu exclusivamente de `WebSearch`.

**Perfis sem nenhum dado real verificável encontrado (46 de 61)** — nenhuma menção ao handle exato apareceu via WebSearch; apenas homônimos/perfis não relacionados ou nenhum resultado algum. Provavelmente contas pequenas/nicho não indexadas pelo buscador, ou handles com possível erro de grafia:

@yikC, @eujoaotorresz, @fabianocarvalhojr, @rafa.grandi, @brusantanna.ai, @vendedorglobal, @oluizmain, @ai, @ana.gsoares, @leosoares.ia, @gabriel.adamuchi, @viverdeia.ai, @ninja.automacoes, @eduardocavalcanti, @lonamkt, @gabrielbarbosa.oficial, @opensession.co, @christiantriad, @amandadinizmkt, @human___academy (possível ligação não confirmada com marca "Human Academy"), @geiss11, @nelmoricalde, @rodrigotadewald, @sujeitoprogramador, @jonathan_kamargo, @marianatorre.s, @marketerhub.ai, @marcelaluzzio, @gestordeaudiencia, @sebintel, @ogabrieeldias, @franklim.gui, @gabrielsamp.ai, @maestrosdaia, @brandsdecoded__, @anatex, @larissagomes.ia, @thiagozaao, @neuwebstudio, @laschuk, @maestroptompts, @faladantasmkt (possível ligação não confirmada com blog "Fala Dantas"), @andrevictor.m, @drisiano, @brun0gpt, @maxcarrau.ia.

**Perfis com sinal real parcial, mas majoritariamente cross-platform/via agregadores de terceiros não oficiais (15 de 61)** — ver seção "Análise Detalhada" acima para detalhes e ressalvas de cada um: @charliehills, @nick_saraev, @nathanhodgson (handle ambíguo entre fontes), @chase.h.ai, @nikolassasso, @jonylan, @allesinisgalli, @leandroladeiran (possível confusão com "Leandro Ladeira"), @oneyaraujo, @geracaotechs, @avora.ai, @rodrigobindes, @noevarner, @lindsay.ia, @yikchanltd.

**Recomendações de higienização de `config/profiles.json`:**
1. Verificar manualmente @leandroladeiran — pode ser erro de digitação de "@leandroladeira" (Leandro Ladeira, criador conhecido do método VTSD).
2. Verificar @nathanhodgson — todas as fontes encontradas referenciam variações do handle (@nathanhodgson_, @nathanhodgson.ai), nunca a forma exata sem sufixo.
3. @yikC e @yikchanltd parecem ser contas distintas (sem evidência de relação) — confirmar se ambas devem permanecer monitoradas.
4. Os 46 perfis sem qualquer presença indexada merecem checagem manual rápida (o handle pode estar correto mas simplesmente não indexado, ou pode haver erro de grafia).
