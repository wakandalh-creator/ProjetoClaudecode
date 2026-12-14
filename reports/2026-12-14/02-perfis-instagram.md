# Análise de Perfis Instagram — 2026-12-14

## ⚠️ Limitação ambiental importante (leia antes do resto do relatório)

Nesta execução, `instagram.com` estava **bloqueado na camada de rede/proxy desta sessão** (erro `ENOTFOUND` em toda tentativa de WebFetch direto), e não apenas protegido pelo anti-bot do próprio Instagram como o módulo pressupõe. Isso foi confirmado de forma independente por todos os 12 lotes de pesquisa. A maioria dos agregadores terceiros usados como fallback (creatordb.app, favikon.com, heepsy.com, motionapp.com, reportei.com, hypeauditor.com) também estava bloqueada para WebFetch direto — só os snippets que o próprio WebSearch extrai dessas páginas puderam ser usados.

Além disso, nos últimos lotes a cota de WebSearch da sessão (compartilhada entre os sub-agentes rodando em paralelo) se esgotou antes de cobrir todos os perfis: `yikchanltd` não chegou a ser pesquisado, e `lindsay.ia`/`faladantasmkt` tiveram apenas a primeira rodada de busca executada.

**Recomendação registrada:** liberar `instagram.com` (e idealmente `www.instagram.com`) na allowlist de rede do ambiente resolveria a maior parte da limitação em execuções futuras. Uma tentativa de solicitar isso automaticamente nesta execução foi feita, mas foi recusada por não haver um usuário disponível para aprovar durante uma rotina agendada — precisa ser feito manually em Settings → Environments, ou aprovado numa próxima execução manual ("Run now") deste monitor.

Como resultado dessas limitações, a cobertura de dados reais de conteúdo (hooks, CTAs, tom de voz) foi baixa para a maioria dos 61 perfis ativos — **nenhum dado foi inventado**; onde a informação não pôde ser verificada, os campos foram deixados vazios e documentados em "Limitações de Dados".

---

## Visão Geral dos Perfis

| Perfil | Categoria | Formato Dominante | Engajamento | Hook/Contexto Padrão |
|--------|-----------|------------------|-------------|-------------|
| @charliehills | creator | carrossel | alto (auto-reportado) | Carrossel didático: hook curto → contraste em negrito → passo-a-passo |
| @yikC | creator | — | — | Não localizado (ver limitações) |
| @eujoaotorresz | creator | — | — | Não localizado com confiança |
| @fabianocarvalhojr | founder | reels | indefinido | Fenômeno nomeado (ex: "a câmera de IA que vigia...") |
| @rafa.grandi | marketing | — | — | Conta pessoal pequena, sem relevância de benchmark |
| @brusantanna.ai | ia | — | — | Bio: "Estrategista de IA" (~79K seguidores, fonte terceira) |
| @vendedorglobal | negocio-digital | — | — | Temas: renda extra, leilões, dropshipping (fonte terceira) |
| @oluizmain | creator | — | — | Bio: "Criatividade sem negócios é uma perda de tempo." |
| @nick_saraev | automacao | — | — | Agência de automação de IA / Maker School |
| @nathanhodgson | ia | reels (inferido) | — | Bio: "Daily tips & tools to master AI..." (handle não 100% confirmado) |
| @ai | ia | — | — | Não localizado |
| @ana.gsoares | marketing | — | — | Não localizado |
| @chase.h.ai | ia | misto | indefinido | "Making AI Simple" + DM "Ready" para mentoria |
| @leosoares.ia | ia | — | — | Não localizado |
| @gabriel.adamuchi | creator | — | — | Não localizado |
| @viverdeia.ai | ia | — | — | Fundador citado: Rafael Milagre (fonte terceira não confirmada) |
| @ninja.automacoes | automacao | — | — | Não localizado |
| @nikolassasso | creator | misto | — | Bio: "vídeos infinitos com IA"; nicho marketing/negócios online |
| @eduardocavalcanti | founder | — | — | Não localizado |
| @jonylan | creator | — | — | Não localizado |
| @allesinisgalli | founder | — | — | Bio: "AI & MARKETING — IA CLUB COMUNIDADE" |
| @lonamkt | marketing | — | — | Não localizado |
| @gabrielbarbosa.oficial | creator | — | — | Não localizado (confundido com @gabigol, não confirmado) |
| @opensession.co | agencia | — | — | Não localizado |
| @leandroladeiran | marketing | — | — | Leandro Ladeira — "marketing de premissas" (conceito, não citação literal) |
| @christiantriad | creator | — | — | Não localizado |
| @oneyaraujo | creator | reels | — | Produto "Código Viral®", especialista em Reels desde 2012 |
| @geracaotechs | ia | reels | alto (qualificado) | Reels com 3,8M–5,5M views citados por agregador; ferramentas/tech |
| @amandadinizmkt | marketing | — | — | Não localizado |
| @human___academy | ia | — | — | Não localizado |
| @geiss11 | creator | — | — | Henrique Geiss — marketing digital/infoprodutos de IA ("InfoApps") |
| @nelmoricalde | creator | — | — | Nelmo Ricalde — sócio da agência Zuvora (IA e Performance) |
| @rodrigotadewald | marketing | — | — | Rodrigo Tadewald — cofundador Asimov Finance/Academy |
| @sujeitoprogramador | ia | — | — | Marca de cursos de programação (Matheus Fraga) |
| @jonathan_kamargo | creator | — | — | Não identificado com confiança |
| @marianatorre.s | marketing | — | — | Não localizado |
| @marketerhub.ai | marketing | — | — | Não localizado |
| @marcelaluzzio | marketing | — | — | Não localizado |
| @gestordeaudiencia | marketing | — | — | Não localizado |
| @sebintel | ia | — | — | Não localizado |
| @avora.ai | agencia | — | — | Não localizado |
| @ogabrieeldias | creator | — | — | Não localizado |
| @rodrigobindes | founder | — | — | Não localizado |
| @franklim.gui | creator | — | — | Não localizado |
| @gabrielsamp.ai | ia | — | — | Não localizado |
| @maestrosdaia | ia | — | — | Não localizado |
| @brandsdecoded__ | marketing | — | — | Não localizado |
| @anatex | creator | — | — | Não localizado |
| @larissagomes.ia | ia | — | — | Não localizado |
| @thiagozaao | creator | — | — | Não localizado |
| @neuwebstudio | agencia | — | — | Não localizado (orçamento de busca esgotado) |
| @laschuk | founder | — | — | Não localizado (orçamento de busca esgotado) |
| @maestroptompts | ia | — | — | Não localizado (orçamento de busca esgotado) |
| @faladantasmkt | marketing | — | — | Busca não executada (orçamento de busca esgotado) |
| @lindsay.ia | ia | — | — | Busca não executada (orçamento de busca esgotado) |
| @andrevictor.m | marketing | — | — | Não localizado |
| @drisiano | creator | — | — | Não localizado |
| @brun0gpt | ia | — | — | Não localizado |
| @maxcarrau.ia | ia | — | — | Não localizado |
| @noevarner | creator | — | médio (qualificado) | Educador/consultor de IA para negócios (fonte terceira) |
| @yikchanltd | creator | — | — | Pesquisa não executada (cota de WebSearch esgotada) |

---

## Análise Detalhada — Perfis com dados reais coletados

### @charliehills
**Categoria:** creator

**Padrões de Hook identificados**
- Formato documentado em newsletter própria do criador: linha de abertura curta (≤40 caracteres) seguida de linha de contraste em negrito (≤40 caracteres) — frequência alta
- Exemplo de carrossel: "How to create social media carousels with 1 prompt: 1. Copy a YouTube video link. 2. Enable 'Thinking' and paste into Gemini..." — frequência média

**Estrutura típica:** Slide 1 hook → Slide 2 tensão/problema → Slides 3-7 passo-a-passo → Slide 8 provas/receipts → Slide 9 erros comuns a evitar → Slide 10 CTA

**CTA dominante:** pergunta reflexiva / DM implícita — variações: salvar o post, repostar, comentar, CTA explícito no último slide

**Tom de voz:** didático, direto, motivacional, pragmático, sistemático

**Formato dominante:** carrossel | **Engajamento estimado:** alto (auto-reportado: crescimento de 22K para 210-243K seguidores em ~1 ano; um reel citado com 11M de views — não verificado de forma independente)

**Temas:** uso de IA (Gemini/Claude) para criar carrosséis, frameworks de hooks e copywriting com IA, crescimento de audiência, Claude Skills (biblioteca de 132 skills gratuitas)

**Limitação de dados:** perfil inacessível diretamente (instagram.com bloqueado). Dados vêm de fontes secundárias (Substack do próprio criador, análises de terceiros ViralBrain/Captureflow, que divergem entre si). Não foi possível confirmar legendas verbatim de posts reais, frequência exata dos modelos de hook, nem tamanho médio de posts educativos.

---

### @fabianocarvalhojr
**Categoria:** founder

**Padrões de Hook identificados**
- Fenômeno nomeado: "A câmera de IA que vigia as mesas do seu restaurante" — frequência alta
- Fenômeno nomeado: "7 departamentos de uma empresa inteira rodando dentro do Claude (dev, design, marketing, financeiro e jurídico)" — frequência média
- Transformação silenciosa: "O Claude organiza as minhas fotos enquanto eu tomo café" — frequência média

**Estrutura típica:** Título/gancho nomeando ferramenta/hack/caso de uso de IA → demonstração rápida em vídeo curto (reel) → CTA pedindo comentário com palavra-chave para receber guia/setup completo no Direct

**CTA dominante:** palavra-chave nos comentários — "comentar palavra-chave para receber link/guia completo no Direct"

**Tom de voz:** informal, didático, entusiasta de tecnologia, direto, com humor leve/meme

**Formato dominante:** reels | **Engajamento estimado:** indefinido (sem dados de curtidas/comentários/views verificados)

**Temas:** IA generativa aplicada a negócios (lasy.ai), Claude Code (plugins/skills/truques), automação com IA, modelos de IA gratuitos

**Limitação de dados:** perfil real localizado (fundador da lasy.ai, ~132K seguidores — fonte de snippet, não confirmada diretamente), mas instagram.com bloqueado impediu acesso direto. Sem contagem de curtidas/comentários/views de nenhum post.

---

### @chase.h.ai
**Categoria:** ia

**Hook:** "Making AI Simple" (posicionamento de bio, frequência alta)

**Estrutura típica:** Bio/posicionamento como educador de ferramentas de IA no-code → conteúdo educativo em Reels/vídeo → CTA para mentoria 1:1 via DM

**CTA dominante:** DM implícita — "DM 'Ready' to Apply For 1:1 Mentorship"

**Tom de voz:** didático, acessível, motivacional, orientado a negócio/monetização

**Formato dominante:** misto | **Engajamento estimado:** indefinido

**Temas:** ferramentas de IA no-code para iniciantes, educação sobre IA, mentoria paga, Claude Code

**Limitação de dados:** dados vieram só de bio replicada em sites de analytics terceiros, não de posts reais. Contagem de seguidores divergente entre fontes (221K–235K, não confiável).

---

### @geracaotechs
**Categoria:** ia

**Formato dominante:** reels | **Engajamento estimado:** alto (qualificado — reels citados com 3,8M a 5,5M de visualizações por um agregador, sem taxa de engajamento real calculada)

**Temas:** plataformas e ferramentas digitais, recomendações de sites/apps, projetos DIY/design, produtividade

**Tom de voz:** prático, utilitário, informativo

**Limitação de dados:** fonte única (resumo de agregador terceiro, ~218,4K seguidores — não confirmado diretamente). Sem hooks, estrutura, CTA ou tom de voz detalhado.

---

### @oneyaraujo
**Categoria:** creator

**Formato dominante:** reels

**Temas:** marketing viral, estratégia de Reels, produto "Código Viral®"

**Tom de voz:** didático, autoridade, comercial

**Limitação de dados:** identificado via artigo editorial de terceiro (Reportei) como produtor de conteúdo desde 2012, especialista em marketing viral — menção de >1,3M seguidores não confirmada por segunda fonte. Sem hooks, CTAs ou estrutura de post reais.

---

### @leandroladeiran
**Categoria:** marketing

**Conceito de hook (não é citação literal):** "Marketing de premissas" — apresentar fatos e deixar a audiência concluir sozinha, em vez de prometer diretamente

**Estrutura típica (conceitual):** Conceito central → explicação com humor → aplicação prática/venda; defende que "todo elemento de um anúncio existe para fazer a pessoa ler a primeira frase do texto"

**Tom de voz:** bem-humorado, direto, persuasivo, didático, autoridade

**Temas:** método VTSD (Venda Todo Santo Dia), copywriting/persuasão, venda de infoprodutos

**Limitação de dados:** é Leandro Ladeira, referência brasileira em copywriting/infoprodutos (Hotmart Galaxy). Nenhuma citação verbatim de post real foi encontrada — os exemplos acima são paráfrases de artigos/vídeos de terceiros sobre ele, não texto copiado de um post. Seguidores estimados 1,8-2M não confirmados.

---

### Outros perfis com contexto parcial (sem conteúdo de post verificável)

| Perfil | O que foi confirmado | Fonte |
|---|---|---|
| @brusantanna.ai | Bruna Santanna, "Estrategista de IA", conta verificada, ~79.208 seguidores | agregador terceiro (instastatistics.com) |
| @vendedorglobal | Marca "Vendedor Global", foco em renda extra/revenda/dropshipping | descrições de vídeos YouTube/Pinterest vinculados |
| @oluizmain | Luiz Main — curso sobre fechar contratos como criador de conteúdo mobile; bio: "Criatividade sem negócios é uma perda de tempo." | site pessoal / bio.site |
| @nick_saraev | Cofundador da agência LeftClick, fundador do Maker School (treinamento de agências de automação com IA) | CreatorDB/Favikon/iQfluence (seguidores divergentes entre fontes) |
| @nathanhodgson | Bio: "Daily tips & tools to master AI & 10x your productivity • Worked with Google, Meta, OpenAI, Anthropic" | CreatorDB — handle exato não confirmado (variações @nathanhodgson_/@nathanhodgson.ai encontradas) |
| @viverdeia.ai | Empresa de educação em IA "Viver de IA"; fundador citado: Rafael Milagre; alegação de 1.200+ clientes | agregador terceiro não verificado |
| @nikolassasso | Bio: "vídeos infinitos com IA"; criador de marketing digital/negócios online desde 2017; atividade recente "diminuída" segundo fonte | CreatorDB (seguidores 206-250K inconsistentes entre fontes) |
| @allesinisgalli | Allessandra Sinisgalli — "AI & MARKETING — IA CLUB COMUNIDADE" | snippet Heepsy |
| @geiss11 | Henrique Geiss (RS), ~45K seguidores, nicho infoprodutos/IA ("InfoApps"), self-reported R$25mi em 3 anos | bio/Linktree/LinkedIn/YouTube |
| @nelmoricalde | Nelmo Ricalde, sócio da "Zuvora Agência de IA e Performance" (Porto Alegre) | LinkedIn/YouTube |
| @rodrigotadewald | Rodrigo Soares Tadewald, cofundador Asimov Finance/Academy, 35 cursos publicados | GitHub/site Asimov/Pinterest |
| @sujeitoprogramador | Marca de cursos de programação de Matheus Fraga ("Fábrica de Aplicativos"/DevLabz) | site oficial/Facebook/Hotmart |
| @noevarner | Descrito por agregador como "educador/consultor de IA para negócios", engajamento "acima da média para a categoria" (não verificado) | creatordb.app (via snippet) |

Nenhum destes teve hooks, CTAs, estrutura narrativa ou citações verbatim confirmados — os campos qualitativos de conteúdo ficaram em branco para não inventar dados.

---

## Perfis Sugeridos pelo Sistema
Não aplicável nesta execução — `config/profiles.json` já tinha 61 perfis ativos (Modo Análise, não Modo Descoberta).

---

## Limitações de Dados

**Causa raiz principal (afeta todos os 61 perfis):** `instagram.com` bloqueado na rede/proxy desta sessão (ENOTFOUND em todo WebFetch direto) — confirmado de forma independente em todos os 12 lotes de pesquisa. A maioria dos agregadores terceiros usados como fallback também foi bloqueada para WebFetch direto (creatordb.app, favikon.com, heepsy.com, motionapp.com, reportei.com, hypeauditor.com); apenas os snippets do WebSearch sobre essas páginas puderam ser usados.

**Causa secundária (lotes finais):** cota de WebSearch da sessão (compartilhada entre os sub-agentes paralelos) se esgotou antes de cobrir todos os perfis.

Perfis sem nenhum dado real coletado (não localizados em nenhuma busca, apesar de múltiplas variações de query — handle exato, nome provável, cruzamento com TikTok/YouTube/Linktree):
@yikC, @eujoaotorresz, @rafa.grandi (conta pessoal pequena, sem relevância de benchmark), @ai, @ana.gsoares, @leosoares.ia, @gabriel.adamuchi, @ninja.automacoes, @eduardocavalcanti, @jonylan, @lonamkt, @gabrielbarbosa.oficial (confundido com @gabigol, não confirmado), @opensession.co, @christiantriad, @amandadinizmkt, @human___academy, @jonathan_kamargo, @marianatorre.s, @marketerhub.ai, @marcelaluzzio, @gestordeaudiencia, @sebintel, @avora.ai, @ogabrieeldias, @rodrigobindes, @franklim.gui, @gabrielsamp.ai, @maestrosdaia, @brandsdecoded__, @anatex, @larissagomes.ia, @thiagozaao, @andrevictor.m, @drisiano, @brun0gpt, @maxcarrau.ia.

Perfis cuja busca não foi concluída por esgotamento de cota de WebSearch da sessão (precisam ser repesquisados em execução futura com cota disponível):
@neuwebstudio, @laschuk, @maestroptompts (apenas 1ª rodada de busca executada), @faladantasmkt, @lindsay.ia (busca não executada), @yikchanltd (busca não executada — possível duplicata de @yikC, não confirmado).

**Ação recomendada para o Lucas:**
1. Liberar `instagram.com` (e `www.instagram.com`) na allowlist de rede do ambiente (Settings → Environments → Default) para que execuções futuras deste monitor consigam fetch direto. Uma solicitação automática disso foi feita durante esta execução e foi recusada por falta de aprovação humana disponível numa rotina agendada.
2. Confirmar manualmente a grafia exata dos ~37 handles não localizados — é possível que vários estejam com erro de digitação ou sejam contas muito pequenas/novas sem indexação.
3. Repetir a pesquisa de `@neuwebstudio`, `@laschuk`, `@maestroptompts`, `@faladantasmkt`, `@lindsay.ia` e `@yikchanltd` numa execução com cota de WebSearch não compartilhada com tantos agentes em paralelo.
