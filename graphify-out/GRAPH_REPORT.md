# Graph Report - LaBottega  (2026-12-21)

## Corpus Check
- 8 files · ~44,095 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 1 file(s) not represented in the graph (top: (none) 1)

## Summary
- 563 nodes · 981 edges · 37 communities (36 shown, 1 thin omitted)
- Extraction: 76% EXTRACTED · 20% INFERRED · 5% AMBIGUOUS · INFERRED: 193 edges (avg confidence: 0.78)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `9c2760db`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Referência rápida de endpoints do Janus
- Interface de tokens semânticos da página de documentação
- Sistema de design Sunna (MASTER)
- Artifice — Pintura do Frontispicio
- Gravura vetorial: estampas em SVG desenhado à mão no documento
- Janus Portrait Artwork
- Paleta do ateliê
- Beholder Process Monitor
- Movimento do ateliê (tokens de tempo e curva)
- Hanging Fabric Banner
- Two-Faced Crowned Figure
- Two-Faced Figure Sharing a Single Body
- Tokens de família tipográfica (--f-head, --f-body, --f-mono)
- Tese de interação (220–560 ms, ease-out longo)
- Guia de integração de um produto com o Janus
- Checklist de integração
- Arquitetura da integração (frontend → backend → Janus)
- Comportamentos: um único <script> IIFE no fim do body, sem dependências
- Modelo Profile (ID = sub, Role, Active)
- Catálogo de componentes da página de documentação
- MASTER — Void Player (guia de uso)
- Convenção: dois modos de leitura (humanos e agentes), modo é apresentação e nunca conteúdo diferente
- MASTER Design System do Ateliê
- Convenção: manter os gêmeos em sincronia (README e index do Janus, mais o JSON de fluxos)
- Componentes com cinco estados
- PATCH /v1/users/:id — atualizar e soft-disable
- Catálogo de animações do ateliê (nove)
- Véu da gravura: três paradas de pergaminho sobre a pintura do frontispício
- Falha de autenticação é uma só — 401 invalid credentials
- reference.md — guia para criar uma página de documentação igual à do Janus
- Movimento da página de documentação (tokens Dev/IA)
- CLAUDE.md — convenções do repositório
- Rationale: não introduzir frameworks; o único recurso externo é o Google Fonts, sempre com reserva serifada do sistema para a página continuar inteira se falhar
- Tokens de escala (--h1, --h2, --body, --code, --lh)
- Espaçamento base 8, escala --s1 (4px) a --s40 (160px)
- Rationale: luminância de fundo 1,2% — penumbra, não preto; a diferença se vê ao lado de #000

## God Nodes (most connected - your core abstractions)
1. `Artifice — Pintura do Frontispicio` - 36 edges
2. `Interface de tokens semânticos da página de documentação` - 26 edges
3. `Referência rápida de endpoints do Janus` - 21 edges
4. `Guia de integração de um produto com o Janus` - 19 edges
5. `Catálogo de componentes da página de documentação` - 18 edges
6. `MASTER Design System do Ateliê` - 16 edges
7. `Paleta do ateliê` - 16 edges
8. `Alegoria do Engenho (artifice) na Bottega do Mestre` - 16 edges
9. `reference.md — guia para criar uma página de documentação igual à do Janus` - 15 edges
10. `Sistema de design Sunna (MASTER)` - 13 edges

## Surprising Connections (you probably didn't know these)
- `Sistema de design Sunna (MASTER)` --semantically_similar_to--> `Sistema de design do guia do Janus (MASTER)`  [INFERRED] [semantically similar]
  sunna/MASTER.md → janus/MASTER.md
- `Rail — o eixo de navegação` --semantically_similar_to--> `Índice lateral sticky / gaveta no celular`  [INFERRED] [semantically similar]
  sunna/MASTER.md → janus/MASTER.md
- `Estados do item do rail` --semantically_similar_to--> `Componentes com cinco estados`  [INFERRED] [semantically similar]
  sunna/MASTER.md → janus/MASTER.md
- `Ouro solar — eixo (--sun-300/400/500/700)` --semantically_similar_to--> `Cor — Modo Dev (escuro, --d-*)`  [INFERRED] [semantically similar]
  sunna/MASTER.md → janus/MASTER.md
- `Movimento Sunna (cubic-bezier 0.4,0,0.2,1)` --semantically_similar_to--> `Tese de interação (220–560 ms, ease-out longo)`  [INFERRED] [semantically similar]
  sunna/MASTER.md → janus/MASTER.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Mecanismo de troca de modo: data-mode, script no head, localStorage, pílula, porta e fallback IA sem JS** — reference_data_mode, reference_head_script, reference_localstorage_mode, reference_comp_seg, reference_porta, reference_rat_progressive_enhancement, claude_conv_dois_modos [EXTRACTED 1.00]
- **Movimento de coisa pesada: curva única, tempos longos, escalonamento em CSS e reduced-motion que anula a animação e não o conteúdo** — master_atelier_tese_interacao, master_atelier_token_ease, master_atelier_token_t_draw, master_atelier_token_stagger, master_atelier_proibicoes_movimento, master_atelier_rat_curva_peso, master_atelier_rat_reduced_motion [EXTRACTED 1.00]
- **Fluxo de login proxiado (front → backend → Janus)** — janus_readme_login, janus_readme_token_response, janus_readme_subject_of, janus_readme_profile_model, janus_readme_single_auth_failure, janus_readme_crazy_back [EXTRACTED 1.00]
- **Fluxo de convite por magic link (criar → aceitar → logar)** — janus_readme_create_invite, janus_readme_invite_token_hash, janus_readme_accept_invite, janus_readme_profile_model, janus_readme_mailer_stub, janus_readme_login [EXTRACTED 1.00]
- **Identidade visual nascida da tapeçaria de Sunna** — sunna_master_hero_tapestry, sunna_master_palette, sunna_master_h1_letterspacing, sunna_master_ornament, sunna_master_rail [INFERRED 0.85]
- **O Ato de Projetar: mestre, compasso, planta, pergaminho e maquete** — assets_artifice_master_figure, assets_artifice_dividers, assets_artifice_fortress_plan, assets_artifice_vellum_scroll, assets_artifice_citadel_model [EXTRACTED 1.00]
- **Arquitetura Militar: planta bastionada, maquete da cidadela e engenhos desenhados** — assets_artifice_fortress_plan, assets_artifice_citadel_model, assets_artifice_engine_drawings [INFERRED 0.85]
- **Cosmos e Estudo: esfera armilar, globo, carta celeste dos putti, busto antigo e volumes** — assets_artifice_armillary_sphere, assets_artifice_terrestrial_globe, assets_artifice_star_chart_panel, assets_artifice_putti, assets_artifice_classical_bust, assets_artifice_leather_books [INFERRED 0.80]
- **Central eye, armored socket, eyestalks and peripheral eyes form one radially symmetric creature** — beholder_assets_beholder_hero_central_eye, beholder_assets_beholder_hero_armored_socket_ring, beholder_assets_beholder_hero_eyestalk_tentacles, beholder_assets_beholder_hero_peripheral_small_eyes, beholder_assets_beholder_hero_radial_symmetry [EXTRACTED 1.00]
- **Blue-black ground, cyan glow and orange ember form the image palette, matching the page's blue-black + cyan tokens with orange as the alert/error accent** — beholder_assets_beholder_hero_blue_black_palette, beholder_assets_beholder_hero_cyan_accent, beholder_assets_beholder_hero_orange_accent, beholder_assets_beholder_hero_design_system_palette [INFERRED 0.88]
- **One central gaze plus many peripheral gazes over a dark field signify simultaneous monitoring of many processes and metrics** — beholder_assets_beholder_hero_central_eye, beholder_assets_beholder_hero_peripheral_small_eyes, beholder_assets_beholder_hero_nebula_background, beholder_assets_beholder_hero_parallel_metric_watching, beholder_assets_beholder_hero_watched_processes [INFERRED 0.82]
- **Celestial Cartography as Network Map** — sunna_assets_hero_opt_constellation_network, sunna_assets_hero_opt_glowing_nodes, sunna_assets_hero_opt_star_chart_cartography, sunna_assets_hero_opt_moon_phase_arc, sunna_assets_hero_opt_network_topology_meaning [INFERRED 0.85]
- **Solar Radiance Motif** — sunna_assets_hero_opt_solar_halo, sunna_assets_hero_opt_golden_crown, sunna_assets_hero_opt_flowing_golden_hair, sunna_assets_hero_opt_sunburst_pendant, sunna_assets_hero_opt_sun_on_horizon [INFERRED 0.85]
- **Nordic Arcana Card Framing** — sunna_assets_hero_opt_banner_tapestry, sunna_assets_hero_opt_runic_border, sunna_assets_hero_opt_rune_glyph_column, sunna_assets_hero_opt_corner_sun_medallions, sunna_assets_hero_opt_tarot_card_framing [INFERRED 0.80]
- **Threshold Tableau: Two Doors, Arch, Columns and Portal Frame the Keeper** — janus_image_warm_lit_door, janus_image_cool_lit_door, janus_image_stone_archway, janus_image_corinthian_columns, janus_image_cosmic_vortex, janus_image_janus_two_faced_figure [EXTRACTED 1.00]
- **Keeper's Regalia: Laurel, Mantle, Toga, Filigree and Key** — janus_image_golden_laurel_crown, janus_image_crimson_mantle, janus_image_white_toga, janus_image_gold_filigree, janus_image_ornate_iron_key [EXTRACTED 1.00]
- **Two-Faced Duality: Opposed Profiles and Opposed Doors Mark Where Authentication Ends and Authorization Begins** — janus_image_left_gazing_face, janus_image_right_gazing_face, janus_image_warm_lit_door, janus_image_cool_lit_door, janus_image_janus_roman_god, janus_image_authn_here_authz_elsewhere, janus_image_authentication_boundary [INFERRED 0.85]
- **Threshold Tableau: Arch, Columns and Open Land Frame the Keeper Standing in the Doorway** — janus_assets_janus_cover_figure_in_the_threshold, janus_assets_janus_cover_stone_archway, janus_assets_janus_cover_marble_columns, janus_assets_janus_cover_landscape_vista, janus_assets_janus_cover_two_faced_figure [EXTRACTED 1.00]
- **Key Hand, Blade Hand: Young Face Over the Key, Elder Face Over the Blade, Reading as Issuance and Expiry** — janus_assets_janus_cover_young_face, janus_assets_janus_cover_iron_key, janus_assets_janus_cover_elder_face, janus_assets_janus_cover_curved_blade_staff, janus_assets_janus_cover_token_lifecycle [INFERRED 0.80]
- **Keeper's Regalia: Twin Laurel Wreaths, Crimson Mantle, Ivory Toga, Gold Brooch and Slate-Blue Hair** — janus_assets_janus_cover_laurel_crowns, janus_assets_janus_cover_crimson_mantle, janus_assets_janus_cover_white_toga, janus_assets_janus_cover_gold_brooch, janus_assets_janus_cover_pale_blue_hair [EXTRACTED 1.00]
- **Two-faced bearer, key, door and arch form the gatekeeper-of-the-threshold motif that stands for authentication** — janus_assets_janus_retrato_two_faced_figure, janus_assets_janus_retrato_ornate_key, janus_assets_janus_retrato_wooden_door, janus_assets_janus_retrato_stone_archway, janus_assets_janus_retrato_authentication_threshold [INFERRED 0.85]
- **Laurel crown, gold-filigreed ivory robe, crimson cloak and fluted columns form the Roman regalia establishing the Janus reference** — janus_assets_janus_retrato_golden_laurel_crown, janus_assets_janus_retrato_ivory_gold_robe, janus_assets_janus_retrato_crimson_cloak, janus_assets_janus_retrato_fluted_columns, janus_assets_janus_retrato_roman_imperial_authority [INFERRED 0.82]
- **Gold, crimson, ice blue and warm stone form the artwork's palette** — janus_assets_janus_retrato_gold_accent, janus_assets_janus_retrato_crimson_accent, janus_assets_janus_retrato_ice_blue_accent, janus_assets_janus_retrato_stone_neutral, janus_assets_janus_retrato_artwork [EXTRACTED 1.00]

## Communities (37 total, 1 thin omitted)

### Community 0 - "Referência rápida de endpoints do Janus"
Cohesion: 0.17
Nodes (20): POST /v1/invites — criar convite, Referência rápida de endpoints do Janus, Resposta genérica anti-enumeração de e-mail, GET /v1/health — healthcheck, POST /v1/auth/magic-link/consume, Magic link de login — POST /v1/auth/magic-link, MAILER_STUB — token devolvido só em dev, POST /v1/password/forgot (+12 more)

### Community 1 - "Interface de tokens semânticos da página de documentação"
Cohesion: 0.13
Nodes (20): Tensão: "recusa a badges coloridos" como traço de família (MASTER) contra os tokens --ok/--err e os selos .m.ok/.m.err (reference), Camadas: conteúdo 0, barra 10, porta 50, toast 60, Componente Barra (.bar) fixa, fundo --surface, filete inferior, Componente Bloco de código (.codewrap > pre + button.copy) com realce .k .s .e .c, Componente Selo de método (.m) com variantes .ok, .err e .loc, Componente Aviso rápido (.toast), role=status, some em 1,8s, Comportamento: cópia de blocos de código com fallback de seleção, Rationale: canto --r de 2px nos dois modos — cantos quase retos, "pedra lavrada" (+12 more)

### Community 2 - "Sistema de design Sunna (MASTER)"
Cohesion: 0.07
Nodes (48): Cor — Modo Dev (escuro, --d-*), Cor — Modo IA (claro, --i-*), Regra de contraste (≥4,5:1 corpo, ≥3:1 interface), Direção de arte — cover.jpg (Janus de duas faces), Modo Dev — interior de mármore à noite, Modo IA — pedra clara e tinta, Por que nenhum token novo sem calcular a razão de contraste, Índice lateral sticky / gaveta no celular (+40 more)

### Community 3 - "Artifice — Pintura do Frontispicio"
Cohesion: 0.14
Nodes (38): Esfera Armilar de Latao Dourado, Balaustrada e Terraco com Candelabros de Pedra, Gibao Negro com Botoes e Galao Dourado, Colinas Azuis no Horizonte, Estante de Livros na Penumbra ao Fundo, Ramo em Urna de Bronze (louro ou oliveira?), Cupula Octogonal de Tijolo Vermelho com Lanterna, Campanario Branco de Marmore junto a Cupula (+30 more)

### Community 4 - "Gravura vetorial: estampas em SVG desenhado à mão no documento"
Cohesion: 0.18
Nodes (11): Convenção: gramática visual compartilhada, temperatura própria por peça; o ateliê não tem cores de estado, Exceção deliberada: a pintura do artífice (assets/artifice.webp) é raster, atmosfera atrás do véu, Estampa do Beholder: olho de pupila vertical e seis olhos sentinelas, Estampa do Dedup: compasso medindo duas folhas idênticas, rubrica em carmim, Estampa: emblema do ateliê (rosa de oito pontas, monograma CA), Estampa do Janus: duas faces opostas num medalhão, chaves cruzadas, Estampa do Sunna: sol de raios e a rede como constelação, Gravura vetorial: estampas em SVG desenhado à mão no documento (+3 more)

### Community 5 - "Janus Portrait Artwork"
Cohesion: 0.09
Nodes (36): Janus Portrait Artwork, Authentication Threshold / Gateway, Authorization Delegated to Token Consumers, Black Sash Belt, Swirling Violet-Blue Cosmic Vortex, Tall Dark Crescent-Bladed Staff, Deep Crimson Accent Color, Crimson-Burgundy Cloak (+28 more)

### Community 6 - "Paleta do ateliê"
Cohesion: 0.18
Nodes (15): Animação: prancha em hover (moldura acende, halo, elevação 5px, seta avança), Componente Prancha (.plate): moldura dupla, gradiente 170°, cinco estados, Paleta do ateliê, Token --gold-bright #E8C65C (hover, monograma, nome iluminado), Token --ground-2 #1C1610 (base do gradiente das pranchas), Token --ink #EDE3D0 (títulos), Token --ink-2 #CDBFA6 (corpo), Token --ink-3 #A3957E (descrição secundária) (+7 more)

### Community 7 - "Beholder Process Monitor"
Cohesion: 0.10
Nodes (35): Alert / Threshold-Breach State, Dark Armored Socket Ring, Beholder Hero Artwork, Beholder Creature Archetype, Beholder Process Monitor, Blue-Black Base Palette, Central Great Eye, Clawed Maw Stalk (upper right) (+27 more)

### Community 8 - "Movimento do ateliê (tokens de tempo e curva)"
Cohesion: 0.15
Nodes (17): Animação: parallax da gravura em translate3d dentro de requestAnimationFrame, Animação: revelação por rolagem com IntersectionObserver e --delay, Movimento do ateliê (tokens de tempo e curva), Proibições de movimento do ateliê: sobressalto, bounce, elastic, rotação, nada abaixo de 300ms, Rationale: o ateliê não é a quinta documentação — é a vitrine, e por isso diverge de propósito, Rationale: a curva desacelera forte no fim — é o que produz a sensação de peso parando com firmeza; pressa é o oposto da tese, Rationale: o escalonamento vem do CSS pela variável --delay; o script só marca is-in — a cascata é decisão de estilo, não de código, Relação com o acervo: o ateliê diverge em fundo, display, movimento e densidade (+9 more)

### Community 9 - "Hanging Fabric Banner"
Cohesion: 0.10
Nodes (32): Hanging Fabric Banner, Night-Blue Gold-Trimmed Cloak, Compass Rose Shoulder Brooch, Constellation Network of Linked Points, Corner Sun Medallions, Evidence Made Visible, Flowing Golden Hair, Glowing Circular Node Points (+24 more)

### Community 10 - "Two-Faced Crowned Figure"
Cohesion: 0.11
Nodes (30): Absence of Rank, Badge or Throne Symbols, Digital Anime-Fantasy Rendering Style, Authentication Boundary, Authentication Here, Authorization Elsewhere, Cool Blue-Lit Wooden Door (Right), Fluted Corinthian Marble Columns, Cosmic Vortex Beneath the Arch, Dark Crescent Scythe-Staff (+22 more)

### Community 11 - "Two-Faced Figure Sharing a Single Body"
Cohesion: 0.12
Nodes (27): Authentication Boundary: the Threshold a Request Must Cross, Authorization Belongs to Whoever Consumes the Token, Out Past the Door, Unresolved: Janus's Canonical Attribute Is a Staff or Rod; the Scythe Belongs to Saturn, Craquelure and Aged Varnish Across the Whole Surface, Deep Crimson Mantle with Gold Embroidery, Dark Curved Blade on a Long Staff, with Draped Banner, Elder Weathered Face, Viewer's Right, Above the Blade, Figure Standing Inside the Arch, Between the Colonnade and the Open Land (+19 more)

### Community 12 - "Tokens de família tipográfica (--f-head, --f-body, --f-mono)"
Cohesion: 0.40
Nodes (6): Cormorant Garamond (display, pesos 300/400 e itálico), Tensão: MASTER diz que as documentações usam Georgia de display, mas reference põe Cormorant Garamond em --f-head do Dev, e o README diz que a Cormorant é o único recurso externo (reference também usa IBM Plex), --f-head no Dev: Cormorant Garamond, Cormorant, Georgia, serif, IBM Plex Mono / ui-monospace (--f-mono), IBM Plex Sans (corpo nos dois modos; display no IA), Tokens de família tipográfica (--f-head, --f-body, --f-mono)

### Community 13 - "Tese de interação (220–560 ms, ease-out longo)"
Cohesion: 0.24
Nodes (10): Porta — troca de modo em 560 ms, Movimento proibido (bounce, parallax, scroll-jacking), Tese de interação (220–560 ms, ease-out longo), Pílula de modo (Dev | IA) com aria-pressed, Tokens de movimento (--ease-out, --t-step, --t-stagger), Por que os passos entram por clique e não por rolagem, prefers-reduced-motion nos dois modos (Janus), Movimento Sunna (cubic-bezier 0.4,0,0.2,1) (+2 more)

### Community 14 - "Guia de integração de um produto com o Janus"
Cohesion: 0.18
Nodes (17): Acessibilidade e responsividade, Contrato de leitura por IA, Botão Copiar contexto para IA, Sistema de design do guia do Janus (MASTER), doc-integracao/index.html — caminho citado no MASTER, Markup de fluxo (ol.flow, data-from/to/method/path), Foco sempre visível (contorno 2px, offset 3px), Estrutura do guia (index.html) (+9 more)

### Community 15 - "Checklist de integração"
Cohesion: 0.17
Nodes (16): Configuração e segredos, ServiceKeyAuth — comparação de tempo constante, DEV_ENV=true — só para teste local, Checklist de integração, Hash local do token de invite (SHA-256), JANUS_URL, Claims do access token (sub, iat/exp, jti, 2fa_verified), JWT_SECRET (HS256, idêntico nos dois lados) (+8 more)

### Community 16 - "Arquitetura da integração (frontend → backend → Janus)"
Cohesion: 0.15
Nodes (15): Arquitetura da integração (frontend → backend → Janus), crazy-back — backend de referência, crazy-front — frontend de referência, FindUserByEmail — varrer páginas (não há busca por e-mail), Regra central — o frontend nunca fala com o Janus, Regra de ouro — o Janus só prova identidade, internal/janus/client.go — cliente HTTP do Janus, Janus — serviço de identidade JWT (+7 more)

### Community 17 - "Comportamentos: um único <script> IIFE no fim do body, sem dependências"
Cohesion: 0.14
Nodes (15): Componente Diálogo (<dialog id="aiDialog">) com textarea somente leitura, Componente hero (.hero.dev-only): arte, eyebrow, h1, parágrafo, Componente Player de fluxo (aside.player, só Dev): SVG de sequência e controles, Componente Busca (.search) com kbd "/" dentro do campo, Componente índice lateral (nav.toc sticky com <details open>), Comportamentos: um único <script> IIFE no fim do body, sem dependências, Comportamento: Copiar contexto para IA — gera Markdown a partir do <main>, Ideia central: um conteúdo só, dois modos de apresentação (+7 more)

### Community 18 - "Modelo Profile (ID = sub, Role, Active)"
Cohesion: 0.18
Nodes (14): POST /v1/invites/accept — aceitar convite (público), Limitação — access token já emitido vale até expirar, ACCESS_TOKEN_TTL — access token dura 15 min, Autenticação (login, refresh, logout, /me), Login — POST /v1/auth/login, Logout — POST /v1/auth/logout, GET /v1/me — identidade pura, sem role, Modelo Profile (ID = sub, Role, Active) (+6 more)

### Community 19 - "Catálogo de componentes da página de documentação"
Cohesion: 0.20
Nodes (12): Token --gold #C9A227 (filetes, emblema, ornamento), Componente Arquitetura: SVG no Dev, .arch-ia (nós e arestas em HTML) no IA, Componente Marca (.brand): SVG de 22px no acento, nome e <small> em mono, Componente Botão (.btn) com variantes .ghost e .sm, Componente Link (a.lnk): sublinhado que desenha da esquerda em --t-hover, Componente Tabela (.tablewrap > table) com rolagem horizontal no contêiner, Componente Aviso (.warn): rótulo em caixa alta e filete superior de 2px no acento, Catálogo de componentes da página de documentação (+4 more)

### Community 20 - "MASTER — Void Player (guia de uso)"
Cohesion: 0.17
Nodes (10): As quatro peças, Como está organizado, Design, La Bottega Caporali de Andrade, Sem dependências, Contrastes (calculados, WCAG), MASTER — Void Player (guia de uso), Tese de interação (+2 more)

### Community 21 - "Convenção: dois modos de leitura (humanos e agentes), modo é apresentação e nunca conteúdo diferente"
Cohesion: 0.25
Nodes (11): Convenção: dois modos de leitura (humanos e agentes), modo é apresentação e nunca conteúdo diferente, Dívida: o Dedup ainda tem a estrutura antiga de dois painéis e deve ser migrado, Comportamento: estado do checklist em localStorage (<peça>-guia-checklist), Componente Checklist (ul.checks) com contador "N de M itens marcados", Componente pílula (.seg) com aria-pressed refletindo o modo, Atributo data-mode="dev|ia" no <html>, com IA como padrão e fallback, Script inline no <head>, antes do <style>, aplicando o modo salvo, Persistência do modo em localStorage (<peça>-guia-mode), sempre com try/catch (+3 more)

### Community 22 - "MASTER Design System do Ateliê"
Cohesion: 0.29
Nodes (11): Convenção: nenhum valor de cor ou espaço solto numa página que não esteja definido no MASTER correspondente, Componente Cartela (.sec__num + .illum): iluminura em volta do algarismo, Componente Preceito (.tenet): grade de duas colunas com numeral romano, MASTER Design System do Ateliê, Corpo: pilha de sans do sistema (-apple-system, Segoe UI, Roboto…), Numeração romana em todo lugar (seções, pranchas, preceitos, ano MMXXVI), Rationale: a cartela não contém o algarismo no SVG para o texto continuar sendo texto, e só marca junta de estrutura — não decora parágrafo, Rationale: a sans sóbria no corpo é o que permite ao display ser dramático sem cansar (+3 more)

### Community 23 - "Convenção: manter os gêmeos em sincronia (README e index do Janus, mais o JSON de fluxos)"
Cohesion: 0.18
Nodes (11): Convenção: manter os gêmeos em sincronia (README e index do Janus, mais o JSON de fluxos), janus/README.md — gêmeo em markdown de janus/index.html, Tensão: "numeração romana em todo lugar" (MASTER) contra a numeração arábica das seções e o h2 .num em mono (reference), Componente Passo de fluxo (li.step) com contador CSS, selo, caminho e atores, Contrato de leitura por IA no HTML (comentário de topo, conteúdo canônico em main), Atributos de dados dos passos de fluxo (data-step, data-from, data-to, data-method, data-path, data-kind), Resumo estruturado em <script type="application/json" id="janus-flows">, O que escrever: como o meu produto usa este sistema, do primeiro passo ao erro mais comum (+3 more)

### Community 24 - "Componentes com cinco estados"
Cohesion: 0.22
Nodes (10): Checklist com estado em localStorage, Bloco de código com botão copiar, Componentes com cinco estados, Card de endpoint (selo de método + caminho), Passo de fluxo (número, método, atores), Payloads em pre com data-kind=request|response|error, Por que o checklist usa try/catch no localStorage, Por que o copiar cai para seleção de texto (+2 more)

### Community 25 - "PATCH /v1/users/:id — atualizar e soft-disable"
Cohesion: 0.22
Nodes (10): POST /v1/users — criar usuário, Toda operação escreve nos dois lados (Janus + tabela local), Trocar e-mail revoga todos os refresh tokens, GET /v1/users/:id — detalhe de usuário, Não existe DELETE — sempre soft-disable, nome obrigatório e aparado (TrimSpace), PATCH /v1/users/:id — atualizar e soft-disable, Por que desativar no produto exige desativar no Janus (+2 more)

### Community 26 - "Catálogo de animações do ateliê (nove)"
Cohesion: 0.22
Nodes (10): Animação: capitular flutuando à esquerda do primeiro parágrafo, Animação: cartela, filetes laterais e volutas em --t-draw escalonadas até 180ms, Animação: emblema em 14 traços com stroke-dasharray (0–1400ms), Animação: filete vertical scaleY de 0 a 1 a partir do topo, Animação: subida escalonada do frontispício (1200→1660ms), Animação: ornamento, filetes crescem do centro para fora em scaleX, Catálogo de animações do ateliê (nove), Rationale: prefers-reduced-motion anula a animação, nunca o conteúdo — a página continua legível e a gravura chega pronta (+2 more)

### Community 27 - "Véu da gravura: três paradas de pergaminho sobre a pintura do frontispício"
Cohesion: 0.24
Nodes (10): Rationale: os três valores do véu vêm de contraste medido no curso do parallax (5,02:1 a 10,53:1) — mexer obriga a refazer a conta, Token --veil-1 rgba(36,28,20,0.62) (topo — a pintura respira), Token --veil-2 rgba(36,28,20,0.88) (40% — título sobre pergaminho), Token --veil-3 rgba(36,28,20,0.97) (72% — restam vestígios), Véu da gravura: três paradas de pergaminho sobre a pintura do frontispício, Landmarks, aria-pressed, aria-live, aria-hidden e .sr para leitor de tela, Pontos de quebra 980px e 640px; testar 375, 768, 1024 e 1440, Contraste: texto comum ≥ 4,5:1, texto grande e bordas ≥ 3:1; calcular a razão de todo token novo (+2 more)

### Community 28 - "Falha de autenticação é uma só — 401 invalid credentials"
Cohesion: 0.28
Nodes (9): Fora de escopo — 2FA e proxy/rate limit, Por que o guia não acrescenta nada ao README, Formato de erro do Janus ({"error": ...}), Erros, rate limit e lockout, Lockout de conta (LOCKOUT_THRESHOLD / DURATION), Por que afrouxar RATE_LIMIT quando o backend é o único chamador, Por que toda falha de login responde igual (tempo e corpo), Rate limit por IP + rota, em memória (+1 more)

### Community 29 - "reference.md — guia para criar uma página de documentação igual à do Janus"
Cohesion: 0.38
Nodes (7): beholder2/index.html — reconstrução experimental gerada a partir de reference.md, Layout do repositório (index, páginas por peça, MASTERs, reference.md), Anatomia da página na ordem do DOM, Esqueleto mínimo em HTML, reference.md — guia para criar uma página de documentação igual à do Janus, Rationale: regra de ouro — copia-se o mecanismo, não a paleta; do Janus vêm estrutura, comportamento e movimento, Componente skip link (.skip) "Pular para o conteúdo"

### Community 30 - "Movimento da página de documentação (tokens Dev/IA)"
Cohesion: 0.33
Nodes (7): Convenção: movimento lento e pesado, nunca elástico; respeitar prefers-reduced-motion, Degradação da porta: com reduced-motion ou sem Element.animate a troca é imediata, Movimento da página de documentação (tokens Dev/IA), Animação da porta: duas folhas fixas, fecha/troca/abre em 280+280ms (Web Animations API), prefers-reduced-motion zera transition, animation e scroll-behavior com !important, Tokens --door-bg / --door-line (folhas da porta), Token --t-step 360ms no Dev, 0ms no IA

### Community 31 - "CLAUDE.md — convenções do repositório"
Cohesion: 0.33
Nodes (6): Convenção: conteúdo em português (pt-BR), manter assim, CLAUDE.md — convenções do repositório, Grafo de conhecimento graphify em graphify-out/, Rationale: sunna.js roda em load e não com defer, deliberadamente, para o layout da folha de estilo já estar aplicado, O repositório é um ateliê de documentação: só os docs, o código dos programas mora fora, sunna/assets/sunna.js só rola o link do rail para a vista em telas < 860px

### Community 32 - "Rationale: não introduzir frameworks; o único recurso externo é o Google Fonts, sempre com reserva serifada do sistema para a página continuar inteira se falhar"
Cohesion: 0.50
Nodes (4): Rationale: não introduzir frameworks; o único recurso externo é o Google Fonts, sempre com reserva serifada do sistema para a página continuar inteira se falhar, Sem build, bundler, gerenciador de pacotes, linter ou testes; abrir os arquivos direto no navegador, Reserva: Georgia, Palatino Linotype, Palatino, serif, Rationale: se o Google Fonts não carregar a página continua inteira, só perde o refinamento do desenho

### Community 33 - "Tokens de escala (--h1, --h2, --body, --code, --lh)"
Cohesion: 0.50
Nodes (4): Escala tipográfica do ateliê (frontispício a versalete), Rationale: letter-spacing largo nos versaletes dá o ar de frontispício gravado — nunca abaixo de 0,16em, font-variant-numeric: tabular-nums em tabelas e códigos de status, Tokens de escala (--h1, --h2, --body, --code, --lh)

### Community 34 - "Espaçamento base 8, escala --s1 (4px) a --s40 (160px)"
Cohesion: 0.67
Nodes (3): Espaçamento base 8, escala --s1 (4px) a --s40 (160px), Rationale: denso no conteúdo e generoso entre blocos — gabinete organizado, não galeria vazia, Escala de espaço base 4: s1 4 a s9 96

### Community 35 - "Rationale: luminância de fundo 1,2% — penumbra, não preto; a diferença se vê ao lado de #000"
Cohesion: 0.67
Nodes (3): Rationale: luminância de fundo 1,2% — penumbra, não preto; a diferença se vê ao lado de #000, Tese visual: penumbra de pergaminho, ouro de folha, componentes emoldurados, Token --ground #241C14 (fundo da página)

## Ambiguous Edges - Review These
- `Sem semáforo: nenhum verde, vermelho ou azul de estado (exceção: carmim do Dedup, que é conteúdo)` → `Tensão: "recusa a badges coloridos" como traço de família (MASTER) contra os tokens --ok/--err e os selos .m.ok/.m.err (reference)`  [AMBIGUOUS]
  MASTER.md · relation: conceptually_related_to
- `Numeração romana em todo lugar (seções, pranchas, preceitos, ano MMXXVI)` → `Tensão: "numeração romana em todo lugar" (MASTER) contra a numeração arábica das seções e o h2 .num em mono (reference)`  [AMBIGUOUS]
  MASTER.md · relation: conceptually_related_to
- `Proibições de movimento do ateliê: sobressalto, bounce, elastic, rotação, nada abaixo de 300ms` → `Tensão: "nenhuma animação abaixo de 300ms" (MASTER) contra 220/280 ms da porta e do hover em reference — conciliável só se a regra valer apenas para o ateliê`  [AMBIGUOUS]
  MASTER.md · relation: conceptually_related_to
- `Relação com o acervo: o ateliê diverge em fundo, display, movimento e densidade` → `Tensão: "nenhuma animação abaixo de 300ms" (MASTER) contra 220/280 ms da porta e do hover em reference — conciliável só se a regra valer apenas para o ateliê`  [AMBIGUOUS]
  MASTER.md · relation: conceptually_related_to
- `Relação com o acervo: o ateliê diverge em fundo, display, movimento e densidade` → `Tensão: MASTER diz que as documentações usam Georgia de display, mas reference põe Cormorant Garamond em --f-head do Dev, e o README diz que a Cormorant é o único recurso externo (reference também usa IBM Plex)`  [AMBIGUOUS]
  MASTER.md · relation: conceptually_related_to
- `Ordem sugerida das seções (arquitetura, segredos, fluxos, contratos, referência, erros, checklist, rodapé)` → `Tensão: "numeração romana em todo lugar" (MASTER) contra a numeração arábica das seções e o h2 .num em mono (reference)`  [AMBIGUOUS]
  reference.md · relation: conceptually_related_to
- `Tokens --ok / --err (sucesso e erro)` → `Tensão: "recusa a badges coloridos" como traço de família (MASTER) contra os tokens --ok/--err e os selos .m.ok/.m.err (reference)`  [AMBIGUOUS]
  reference.md · relation: conceptually_related_to
- `Tokens de escala (--h1, --h2, --body, --code, --lh)` → `Tensão: "numeração romana em todo lugar" (MASTER) contra a numeração arábica das seções e o h2 .num em mono (reference)`  [AMBIGUOUS]
  reference.md · relation: conceptually_related_to
- `--f-head no Dev: Cormorant Garamond, Cormorant, Georgia, serif` → `Tensão: MASTER diz que as documentações usam Georgia de display, mas reference põe Cormorant Garamond em --f-head do Dev, e o README diz que a Cormorant é o único recurso externo (reference também usa IBM Plex)`  [AMBIGUOUS]
  reference.md · relation: conceptually_related_to
- `IBM Plex Sans (corpo nos dois modos; display no IA)` → `Tensão: MASTER diz que as documentações usam Georgia de display, mas reference põe Cormorant Garamond em --f-head do Dev, e o README diz que a Cormorant é o único recurso externo (reference também usa IBM Plex)`  [AMBIGUOUS]
  reference.md · relation: conceptually_related_to
- `Movimento da página de documentação (tokens Dev/IA)` → `Tensão: "nenhuma animação abaixo de 300ms" (MASTER) contra 220/280 ms da porta e do hover em reference — conciliável só se a regra valer apenas para o ateliê`  [AMBIGUOUS]
  reference.md · relation: conceptually_related_to
- `Componente Selo de método (.m) com variantes .ok, .err e .loc` → `Tensão: "recusa a badges coloridos" como traço de família (MASTER) contra os tokens --ok/--err e os selos .m.ok/.m.err (reference)`  [AMBIGUOUS]
  reference.md · relation: conceptually_related_to
- `Regras de implementação Sunna` → `--stone — token citado no rótulo de grupo mas não definido`  [AMBIGUOUS]
  sunna/MASTER.md · relation: conceptually_related_to
- `Card de endpoint (selo de método + caminho)` → `Não existe DELETE — sempre soft-disable`  [AMBIGUOUS]
  janus/MASTER.md · relation: conceptually_related_to
- `janus/index.html — versão interativa do guia` → `doc-integracao/index.html — caminho citado no MASTER`  [AMBIGUOUS]
  janus/MASTER.md · relation: references
- `Oculos Modernos de Aro Fino (Anacronismo)` → `Alegoria do Engenho (artifice) na Bottega do Mestre`  [AMBIGUOUS]
  assets/artifice.webp · relation: conceptually_related_to
- `Desenhos de Engenhos de Madeira (maquinas de sitio ou de elevacao?)` → `Alegoria do Engenho (artifice) na Bottega do Mestre`  [AMBIGUOUS]
  assets/artifice.webp · relation: conceptually_related_to
- `Busto Classico de Marmore, Barbado (Homero/Platao?)` → `Estatua Feminina de Marmore com Lanca (Minerva?)`  [AMBIGUOUS]
  assets/artifice.webp · relation: conceptually_related_to
- `Busto Classico de Marmore, Barbado (Homero/Platao?)` → `Alegoria do Engenho (artifice) na Bottega do Mestre`  [AMBIGUOUS]
  assets/artifice.webp · relation: conceptually_related_to
- `Torre Esguia ao Centro do Panorama (identidade incerta)` → `Contexto Florentino e Mecenato Renascentista`  [AMBIGUOUS]
  assets/artifice.webp · relation: conceptually_related_to
- `Ramo em Urna de Bronze (louro ou oliveira?)` → `Alegoria do Engenho (artifice) na Bottega do Mestre`  [AMBIGUOUS]
  assets/artifice.webp · relation: conceptually_related_to
- `Small Peripheral Eyes with Cyan Irises` → `Clawed Maw Stalk (upper right)`  [AMBIGUOUS]
  beholder/assets/beholder-hero.jpg · relation: conceptually_related_to
- `Small Peripheral Eyes with Cyan Irises` → `Eye Count vs Metric Count (uncertain)`  [AMBIGUOUS]
  beholder/assets/beholder-hero.jpg · relation: conceptually_related_to
- `Clawed Maw Stalk (upper right)` → `Maw-as-Termination Reading (uncertain)`  [AMBIGUOUS]
  beholder/assets/beholder-hero.jpg · relation: conceptually_related_to
- `Beholder Process Monitor` → `Gauge / Meter Needle Reading (uncertain)`  [AMBIGUOUS]
  beholder/assets/beholder-hero.jpg · relation: conceptually_related_to
- `Beholder Process Monitor` → `Maw-as-Termination Reading (uncertain)`  [AMBIGUOUS]
  beholder/assets/beholder-hero.jpg · relation: conceptually_related_to
- `RSS / CPU / NVIDIA VRAM Metrics` → `Eye Count vs Metric Count (uncertain)`  [AMBIGUOUS]
  beholder/assets/beholder-hero.jpg · relation: conceptually_related_to
- `Flat Orange Needle Stroke Across Pupil` → `Gauge / Meter Needle Reading (uncertain)`  [AMBIGUOUS]
  beholder/assets/beholder-hero.jpg · relation: conceptually_related_to
- `Hanging Fabric Banner` → `Real Textile or Digital Banner Mockup`  [AMBIGUOUS]
  sunna/assets/hero-opt.jpg · relation: conceptually_related_to
- `Vertical Rune Glyph Columns` → `Undeciphered Rune Meaning`  [AMBIGUOUS]
  sunna/assets/hero-opt.jpg · relation: conceptually_related_to
- `Sun on the Water Horizon` → `Sunrise or Sunset Ambiguity`  [AMBIGUOUS]
  sunna/assets/hero-opt.jpg · relation: conceptually_related_to
- `Circled Glyph of Three Stacked Bars` → `Sunna Network Mapping Program`  [AMBIGUOUS]
  sunna/assets/hero-opt.jpg · relation: conceptually_related_to
- `Ornate Iron Key Held in the Right Hand` → `Single Key Rather Than Crossed Keys`  [AMBIGUOUS]
  janus/image.jpg · relation: conceptually_related_to
- `Dark Crescent Scythe-Staff` → `JWT Identity Token`  [AMBIGUOUS]
  janus/image.jpg · relation: conceptually_related_to
- `Dark Crescent Scythe-Staff` → `Scythe-Staff Meaning Unresolved`  [AMBIGUOUS]
  janus/image.jpg · relation: conceptually_related_to
- `Cosmic Vortex Beneath the Arch` → `Divergence from the Page's Engraving Medallion Motif`  [AMBIGUOUS]
  janus/image.jpg · relation: conceptually_related_to
- `Palette: Gold, Crimson, Glacial Blue, Warm Stone` → `Divergence from the Page's Engraving Medallion Motif`  [AMBIGUOUS]
  janus/image.jpg · relation: conceptually_related_to
- `Digital Anime-Fantasy Rendering Style` → `Divergence from the Page's Engraving Medallion Motif`  [AMBIGUOUS]
  janus/image.jpg · relation: conceptually_related_to
- `Divergence from the Page's Engraving Medallion Motif` → `Single Key Rather Than Crossed Keys`  [AMBIGUOUS]
  janus/image.jpg · relation: conceptually_related_to
- `Dark Curved Blade on a Long Staff, with Draped Banner` → `Unresolved: Janus's Canonical Attribute Is a Staff or Rod; the Scythe Belongs to Saturn`  [AMBIGUOUS]
  janus/assets/janus-cover.jpg · relation: conceptually_related_to
- `Golden Spiral Vortex Turning in the Sky` → `Token Lifecycle: Issuance at One Hand, Expiry and Revocation at the Other`  [AMBIGUOUS]
  janus/assets/janus-cover.jpg · relation: conceptually_related_to
- `Stern Second Face Turned the Other Way` → `Issue / Verify Duality`  [AMBIGUOUS]
  janus/assets/janus-retrato.jpg · relation: semantically_similar_to
- `Tall Dark Crescent-Bladed Staff` → `Janus, Roman God of Doors and Thresholds`  [AMBIGUOUS]
  janus/assets/janus-retrato.jpg · relation: conceptually_related_to
- `Tall Dark Crescent-Bladed Staff` → `Saturn/Chronos Sickle Iconographic Conflation`  [AMBIGUOUS]
  janus/assets/janus-retrato.jpg · relation: conceptually_related_to
- `Tall Dark Crescent-Bladed Staff` → `Token Lifetime / Expiry`  [AMBIGUOUS]
  janus/assets/janus-retrato.jpg · relation: conceptually_related_to
- `Swirling Violet-Blue Cosmic Vortex` → `Token Lifetime / Expiry`  [AMBIGUOUS]
  janus/assets/janus-retrato.jpg · relation: conceptually_related_to

## Knowledge Gaps
- **105 isolated node(s):** `Token --surface-2 #3F2F1E (realce raro)`, `Token --sepia #C19B63 (subtítulo em itálico, metadados)`, `Token --ink #EDE3D0 (títulos)`, `Token --ink-2 #CDBFA6 (corpo)`, `Token --ink-3 #A3957E (descrição secundária)` (+100 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 113 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Sistema de design do guia do Janus (MASTER)` connect `Guia de integração de um produto com o Janus` to `Componentes com cinco estados`, `Sistema de design Sunna (MASTER)`, `Falha de autenticação é uma só — 401 invalid credentials`, `Tese de interação (220–560 ms, ease-out longo)`?**
  _High betweenness centrality (0.039) - this node is a cross-community bridge._
- **What connects `Token --surface-2 #3F2F1E (realce raro)`, `Token --sepia #C19B63 (subtítulo em itálico, metadados)`, `Token --ink #EDE3D0 (títulos)` to the rest of the system?**
  _105 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Interface de tokens semânticos da página de documentação` be split into smaller, more focused modules?**
  _Cohesion score 0.12631578947368421 - nodes in this community are weakly interconnected._
- **Why does `reference.md — guia para criar uma página de documentação igual à do Janus` connect `reference.md — guia para criar uma página de documentação igual à do Janus` to `Interface de tokens semânticos da página de documentação`, `Comportamentos: um único <script> IIFE no fim do body, sem dependências`, `Catálogo de componentes da página de documentação`, `Convenção: dois modos de leitura (humanos e agentes), modo é apresentação e nunca conteúdo diferente`, `MASTER Design System do Ateliê`, `Convenção: manter os gêmeos em sincronia (README e index do Janus, mais o JSON de fluxos)`, `Véu da gravura: três paradas de pergaminho sobre a pintura do frontispício`, `Movimento da página de documentação (tokens Dev/IA)`?**
  _High betweenness centrality (0.038) - this node is a cross-community bridge._
- **Should `Sistema de design Sunna (MASTER)` be split into smaller, more focused modules?**
  _Cohesion score 0.06560283687943262 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Sem semáforo: nenhum verde, vermelho ou azul de estado (exceção: carmim do Dedup, que é conteúdo)` and `Tensão: "recusa a badges coloridos" como traço de família (MASTER) contra os tokens --ok/--err e os selos .m.ok/.m.err (reference)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `Numeração romana em todo lugar (seções, pranchas, preceitos, ano MMXXVI)` and `Tensão: "numeração romana em todo lugar" (MASTER) contra a numeração arábica das seções e o h2 .num em mono (reference)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._