# 📌 Ponto de Parada — Portal Projeto Músico de Apoio & Sinfonia da Permanência

**Última atualização válida:** 13/12/2026 (21h15)  
**Versão atual do site:** `v3.6` (Arquitetura Multipágina 14 páginas · Domínio Oficial **`https://musicodeapoio.mus.br`** + `www.musicodeapoio.mus.br` ativo com HTTPS no Cloudflare Workers · Carrossel Multimídia Acessível + Galeria Filtrável `galeria.html` + 7 vídeos YouTube `@musicoapoioifscsje` + 7 fotos WebP otimizadas)  
**Desenvolvido por:** Prof. Humberto Luz Oliveira — IFSC Câmpus São José  
**Diretório local do portal:** `musico-apoio/site-2027/`  
**Repositório GitHub (Público):** https://github.com/Humba-IFSC/musico-apoio-portal  
**Portal Online Oficial (Domínio Próprio · HTTPS Cloudflare):** https://musicodeapoio.mus.br *(espelho legado: `https://musico-apoio-ifsc-sje.hloliveira.workers.dev`)*

---

## 🤖 Agente Oficial para Continuar o Desenvolvimento

Para manter 100% do design gráfico (cores IFSC, tipografia Open Sans, acessibilidade eMAG/WCAG/TEA, menus expansíveis e estrutura multipágina) nas próximas sessões — seja para **adicionar** novos projetos/eventos/apostilas ou **remover/arquivar** páginas antigas — basta invocar o agente oficial já instalado no Antigravity:

- **Nome do Agente (Skill):** `maestro-web-musico-apoio` (**Agente Maestro Web**)
- **Arquivo da Skill (Antigravity):** `.agents/skills/maestro-web-musico-apoio/SKILL.md`
- **Espelho Portável (para o GitHub do site):** `musico-apoio/site-2027/AGENTE_MAESTRO_WEB.md`
- **Frase pronta para retomar em qualquer sessão futura:**
  > *"Zack, acione o agente **maestro-web-musico-apoio** e retome o **Ponto_de_Parada.md** do site Músico de Apoio."*

### Skill Pedagógica Complementar (Série Semanal 2027)
- **Nome da Skill:** `levadas-fraseados-semanal` (`.agents/skills/levadas-fraseados-semanal/SKILL.md`)
- **Template de Roteiro:** `.agents/skills/levadas-fraseados-semanal/resources/template-roteiro-lfs.md` (com cópia editável local em `musico-apoio/Prospectar/TEMPLATE_ROTEIRO_LFS.md`)
- **Finalidade:** planejar, roteirizar e catalogar os episódios de 10 a 15 minutos da série **"Levadas & Fraseados Semanal — Projeto Músico de Apoio (IFSC-SJE)"**, articulando kits multimídia (`MP4`/`MP3`/`PDF`), Abordagem Triangular, adaptações inclusivas (IVS/NAPNE) e o futuro *Livro de Coletâneas Multimídia*.

### Skill de Produção Musical & Partituras (Fábrica de Partituras — Validada em 13/12/2026)
- **Nome da Skill:** `fabrica-partituras-musico-apoio` (`.agents/skills/fabrica-partituras-musico-apoio/SKILL.md`)
- **Scripts reutilizáveis:** `scripts/analisar_harmonia.py`, `scripts/montar_mscz_cifrado.py`, `scripts/gerar_partes_instrumento.py` e `scripts/gerar_irealpro.py`.
- **Finalidade:** linha de produção sequencial a partir do **MuScriptor** (`muscriptor.kyutai.org`) + **cifra/letra do Cifra Club** (regra oficial de tonalidade para os alunos) → análise harmônica automática → grade cifrada no padrão **MuseScore `4.7.8` / `4.70+`** (`<harmonyInfo>`) → **partes individuais por instrumento** (*partitura + tablatura + cifras + letras-guia sem sobreposição em `<StaffText>` 8 pt alinhado no tempo 1* + **adaptação automática de Baixo 5 cordas → Baixo 4 cordas `EADG`**) → arquivo nativo **iReal Pro** (`.html` `irealb://` com `1r34LbKcu7` + `obfusc50`), integrado ao fluxo de 11 apps Android em `musico-apoio/Dicas-e-Estudos/FLUXO_TRABALHO_APPS_TEORIA_PRATICA.md`.
- **Piloto validado (13/12/2026):** *Man in the Mirror* (Michael Jackson — versão Lari Basilio, transcrição Humberto L. Oliveira) em `musico-apoio/Repertorio/Man-In-The-Mirror/lari-basilio-man-in-the-mirror/` (187 cifras, 11 seções, 82 letras-guia limpas, 7 partes individuais incluindo `02b_contrabaixo-4-cordas-eadg.mscz` e `man-in-the-mirror-irealpro.html` testado com sucesso). MuseScore da máquina atualizado para **`4.7.8`** (AppImage em `/opt/musescore/` + `/usr/local/bin/mscore`, Flatpak `4.7.5` removido).

---

## ✅ Histórico do que foi Concluído na Última Sessão Válida (12/12/2026 — Carrossel Multimídia Acessível & Galeria `v3.6`)

- **Canal oficial criado e integrado (`@musicoapoioifscsje`):** link do canal `https://www.youtube.com/@musicoapoioifscsje` adicionado ao rodapé global das **14 páginas**, à vitrine da Home, à página da Banda RAC & Roll e à nova página `galeria.html`.
- **Otimização das 7 fotografias em `assets/img/galeria/`:** conversão para `.webp` leve com remoção das barras de player de vídeo nas capturas de tela e nomes semânticos (redução de **4,0 MB → 694 KB**, **-83%**), preservando proporção 3:4 nas 3 fotos verticais.
- **Catálogo central de mídia (`scripts/galeria_dados.json`):** 14 registros catalogados (7 vídeos do YouTube sob demanda + 7 fotos `.webp` com textos `alt` descritivos e legendas de impacto), permitindo adicionar novos vídeos futuramente em segundos.
- **Componente Carrossel Acessível (`assets/css/style.css` e `assets/js/main.js`):** navegação manual (botões, indicadores numerados, teclado `ArrowLeft`/`ArrowRight` e touch swipe), **zero autoplay** (TEA/NAPNE), reset automático de vídeo ao trocar de slide, fachada YouTube com capa real (`youtube-nocookie.com`, `mute=1`) e compatibilidade total com **Alto Contraste (WCAG AAA)** e **Conforto Sensorial**.
- **Inserção estratégica em 3 camadas via `scripts/build_site.py`:**
  1. `index.html`: Vitrine audiovisual de destaque (8 itens) logo abaixo do Hero com CTA para `galeria.html` e `parcerias.html`.
  2. `parcerias.html`: Mini-carrossel de provas visuais (4 itens) voltado a editais, emendas parlamentares e empresas parceiras.
  3. `projeto-rac-and-roll.html`: Carrossel dedicado da Banda RAC & Roll (7 itens).
  4. **Nova página `galeria.html`** (no submenu *Eventos ▾*): acervo completo (14 registros) com botões de filtro acessíveis (`Todos`, `Músico de Apoio`, `Banda RAC & Roll`, `Eventos IFSC`, `Somente Vídeos`, `Somente Fotos`).
- **Validação & Publicação (`v3.6`):** 14/14 páginas regeneradas (`LINK CHECK OK` para links internos e assets locais), `node --check` aprovado em `main.js` e `calculadoras.js`, zero atributo `autoplay`, zero `Prof. Dr.`, VLibras e crédito de rodapé conferidos em 100% das páginas. Deploy concluído no Cloudflare Workers (`https://musico-apoio-ifsc-sje.hloliveira.workers.dev`, Version ID: `b0c6cb8a-bf3e-448d-8383-d77f837d8811`) e sincronizado com o GitHub.

### Histórico Anterior (`v3.5` · 07/12/2026 — Correção Terminológica Institucional)

- **Substituição global de "Programa" / "Programa Guarda-Chuva" por "Projeto" / "Projeto de Pesquisa" em 100% das 13 páginas (`scripts/build_site.py`):**
  - Cabeçalho global (`<title>` e `.brand-subtitle`): atualizado para `Projeto Músico de Apoio — IFSC São José` e `Projeto de Pesquisa · IFSC São José`.
  - Rodapé global (13 páginas): atualizado para `Projeto Músico de Apoio & Sinfonia da Permanência` e `Projeto de Pesquisa com fins educacionais e de bem-estar estudantil (Editais nº 12/2025 e nº 16/2026/PROPPI/DAE — Reitoria IFSC)`.
  - `index.html`, `projeto.html`, `projeto-rac-and-roll.html`, `projetos-futuros.html`, `parcerias.html`, `eventos-2027.html`, `apostilas.html` e metadados (`<meta name="description">`): removidas todas as menções a "Programa" e "Guarda-Chuva", explicitando o caráter de projeto de pesquisa com fins educacionais e de bem-estar ao jovem educando desenvolvido com recursos do edital PROPPI/DAE via Reitoria.
- **Validação & Publicação (`v3.5`):** 13/13 páginas regeneradas (`LINK CHECK OK`), sintaxe JS verificada (`main.js` e `calculadoras.js`), zero ocorrências de `programa`, `guarda-chuva`, `autoplay` (atributo) ou `Prof. Dr.`. Deploy concluído no Cloudflare Workers (`https://musico-apoio-ifsc-sje.hloliveira.workers.dev`, Version ID: `d324d5f4-d5bc-47a4-9bc6-0a3b4cc2e2f8`).

### Histórico Anterior (`v3.4` · 26/11/2026 — Transparência no Uso de IAG)

- **Nota global no rodapé (13 páginas via `scripts/build_site.py`):** mantido o crédito original e adicionada a menção *"Desenvolvimento experimental e testes de acessibilidade assistidos por IAG (Google), sob validação humana"* linkando diretamente para `equipe.html#declaracao-etica`.
- **Cláusula completa em `equipe.html` (`#declaracao-etica`):** adicionada à caixa de declarações institucionais a cláusula de transparência no uso de Inteligência Artificial Generativa (IAG) da Google para desenvolvimento de código estático e testes de acessibilidade (eMAG 3.1 / WCAG 2.2 AA / TEA-NAPNE), reafirmando concepção pedagógica, validação humana e zero submissão de dados pessoais de estudantes.
- **Design System & Gerador (`assets/css/style.css` e `scripts/build_site.py`):** estilização de contraste WCAG AA/AAA em `.footer-bottom a`, `scroll-margin-top: 96px` em `.ethics-box[id]` e suporte a `#fragment` no validador de links internos do `build_site.py`.
- **Validação & Publicação (`v3.4`):** 13/13 páginas regeneradas (`LINK CHECK OK`), sintaxe JS verificada (`main.js` e `calculadoras.js`), zero atributo `autoplay` e zero `Prof. Dr.`. Deploy concluído no Cloudflare Workers (`https://musico-apoio-ifsc-sje.hloliveira.workers.dev`, Version ID: `b384913c-c910-4f23-a511-b152d1d144c8`).

### Histórico Anterior (`v3.3` · 25/11/2026 — Integração Recíproca NeDEC)

- **Link recíproco (mão dupla) com o NeDEC / CNPq (`https://ensino-ifsc.hloliveira.workers.dev/nedec/`):**
  - Rodapé global das **13 páginas** (`scripts/build_site.py`): adicionado link institucional **`Grupo de Pesquisa NeDEC — IFSC / CNPq ↗`** em *Acervos e Links Institucionais*.
  - **`projeto.html`:** adicionado link direto **`Ficha oficial do projeto no NeDEC / CNPq ↗`** (`https://ensino-ifsc.hloliveira.workers.dev/nedec/projetos.html#musico-apoio-pesquisa`) no card principal *Músico de Apoio (Pesquisa & Tutoria)*.
  - **`equipe.html`:** referência ao **`NeDEC`** no card do **Prof. Humberto Luz Oliveira** transformada em link clicável para `https://ensino-ifsc.hloliveira.workers.dev/nedec/`.
- **Validação & Publicação (`v3.3`):** 13/13 páginas regeneradas via `scripts/build_site.py`, `LINK CHECK OK` (100% dos links internos válidos), sintaxe JS verificada (`main.js` e `calculadoras.js`), zero atributo `autoplay` e zero `Prof. Dr.`. Deploy concluído no Cloudflare Workers (`https://musico-apoio-ifsc-sje.hloliveira.workers.dev`, Version ID: `d5d9e397-8a70-4518-ac1e-fc0ac0123747`) em sincronia com o deploy do NeDEC (`https://ensino-ifsc.hloliveira.workers.dev/nedec/`, Version ID: `7dbb49bb-0f1e-4867-aefc-57ea8d154cac`).

### Histórico Anterior (`v3.2` · 22/11/2026 — Prospecção & Vitrine)

### 1. Sala de Estratégia Interna (`musico-apoio/Prospectar/` — Estritamente Local / Privado)
Criados os 3 documentos táticos de planejamento e captação (mantidos fora do site público e fora do GitHub público):
- `musico-apoio/Prospectar/PAUTA_REUNIAO_EQUIPE_2027.md` — Pauta de deliberação com a equipe (estudos semanais por instrumento, fechamento de 3 orçamentos por rubrica `20RL` GND 4/3 e `2994`/FEESC com previsão de taxa administrativa, e enquadramento jurídico do *Livro de Coletâneas Multimídia*).
- `musico-apoio/Prospectar/AGENDA_ACOES_2027.md` — Cronograma em 4 fases (Nov/2026 a Nov/2027) com estratégia federal (MDE/LDB), articulação estadual (ALESC) e empresas de São José.
- `musico-apoio/Prospectar/DOSSIE_EXECUTIVO_CAPTACAO_2027.pdf` — Dossiê de 2 páginas A4, 100% impessoal e apartidário, com entregas de 2026, rubricas de 2027, vias legais (MEC/IFSC, FEESC Lei nº 8.958/1994 e Res. CONSUP/IFSC nº 61/2016) e QR Code para `/parcerias`.

### 2. Vitrine Institucional Pública (`v3.2` — 13 Páginas HTML)
- **Nova página `parcerias.html` (*Parcerias & Captação 2027*):** adicionada ao submenu **Projetos ▾**, ao card da Home (`4 Subpáginas`), ao Hero e ao rodapé; apresenta provas de entrega 2026, 3 frentes de investimento 2027 vinculadas a MDE/LDB (`20RL` GND 4/3, `2994`/PNAES/FEESC) e caminhos legais de apoio de forma 100% impessoal.
- **Upgrade de `projetos-futuros.html`:** transformada em *Painel de Prospecção & Roadmap 2027* com selos de maturidade (`Em Desenvolvimento`, `Em Discussão com a Equipe`, `Em Captação`).
- **Upgrade de `apostilas.html`:** nova seção *"Estudos Semanais por Instrumento & Livro de Coletâneas Multimídia (Em Desenvolvimento · 2027)"* (Baixo Elétrico, Violão/Guitarra, Teclado e futuro E-book/MP3/MP4/PDF), sem citar nomes de discentes em definição.
- **Upgrade de `eventos-2027.html`:** inclusão do **Didascálico (Mostra de Arte e Cultura do IFSC — Novembro)** junto à 24ª SNCT/MCC 2027 como marcos de culminância e prestação de contas.
- **Design System (`assets/css/style.css`):** adição do modificador `.pill--amber` para selos de captação e metas.
- **Integridade validada (`v3.2`):** 13/13 páginas geradas via `scripts/build_site.py`, zero links quebrados, zero `autoplay`, zero strings partidárias/sigilosas/desatualizadas e crédito preservado em todas as páginas.
- **Atualização de Domínio Provisório (22/11/2026 — 20h22):** URL pública do Cloudflare Workers renomeada de `musico-apoio-ifsc.hloliveira.workers.dev` para `https://musico-apoio-ifsc-sje.hloliveira.workers.dev` (com descontinuação do worker antigo para evitar duplicidade) e regeneração do `DOSSIE_EXECUTIVO_CAPTACAO_2027.pdf` com link e QR Code atualizados.

---

### Histórico Anterior Consolidado (`v1.0 → v3.1`, 20–21/11/2026)
- **Design System Oficial IFSC 2017** em `assets/css/style.css`: paleta oficial (`#32A041`, `#1F6E2A`, `#C8191E`), fonte **Open Sans** (+ `JetBrains Mono` para fórmulas), logomarca horizontal oficial do IFSC (`assets/img/ifsc-horizontal-cor.png` e `ifsc-horizontal-branco.png`), sem mascotes.
- **Acessibilidade Total (eMAG 3.1 · WCAG 2.2 AA · TEA/NAPNE):** barra no topo com `Alt+1` a `Alt+5`, controle de fonte (`A-`/`A`/`A+`), **Alto Contraste (WCAG AAA)** e **Conforto Sensorial** persistidos entre páginas (`localStorage`), widget **VLibras** e **zero autoplay** de áudio/vídeo.
- **Arquitetura Multipágina Guarda-Chuva** com **menus horizontais e submenus verticais expansíveis**:
  1. `index.html` — **Início** (Hero editorial + ilustração SVG do Domo 2V/ondas + 6 cards de entrada rápida).
  2. **Projetos ▾** *(Guarda-Chuva)*: `projeto.html`, `projeto-rac-and-roll.html`, `projetos-futuros.html`, `parcerias.html`.
  3. `oficinas.html` — **Oficinas** (participação no EMI + Estúdio Digital: Metrônomo e Diapasão Web Audio sob clique).
  4. **Eventos ▾**: `eventos.html` (Portfólio 2026) e `eventos-2027.html` (Agenda 2027 com 24ª SNCT/MCC e Didascálico).
  5. **Tecnologia Social ▾**: `tecnologia-social.html` (Manual) e `apostilas.html` (Apostilas + Estudos Semanais 2027).
  6. **Sinfonia & Inovação ▾**: `sinfonia-inovacao.html` (Calculadoras Client-Side) e `sinfonia-bncc.html` (Matriz BNCC & 7 Encontros).
  7. `equipe.html` — **Equipe e Ética** (ficha técnica, 6 ODS da ONU, Declaração de Acessibilidade e conformidade LGPD/ECA/Lei 9.610/1998).
- **Créditos oficiais conferidos:** `Prof. Humberto Luz Oliveira` (sem "Prof. Dr.") + crédito no rodapé de todas as 13 páginas; `Fábio Henrique de Carvalho Bartelega`; `Prof. Jorge Luiz Pereira`.

---

## 📋 Próximos Passos Sugeridos (Backlog para Próximas Sessões)

### 🧭 Onde Paramos & Recados Diretos para a Próxima Sessão (12/12/2026)

1. **Canal Oficial do YouTube criado e integrado:** `Projeto Músico de Apoio — IFSC São José` (`https://www.youtube.com/@musicoapoioifscsje`, ID `UCFr1cuIVfgErmg5jRUmwQFA`).
2. **Já estão no ar na `v3.6` (14 registros em `scripts/galeria_dados.json`):**
   - **7 vídeos no YouTube:** 5 da Banda RAC & Roll na Feira de Jogos 2026.2 (`zLS7ShNT5zo`, `RKaf_Ou_gNs`, `7Mv1wv8KrrA`, `qN4E_m-SGig`, `jYD6ztZh4Fs`), 1 do evento de encerramento do IFSC / projeto da Prof.ª Deise (`2VpOsZeIoUo`) e 1 do Aulão Musical de Vestibular (`t1BAm_mXt-0`).
   - **7 fotos `.webp` otimizadas** (694 KB no total) em `assets/img/galeria/`.
3. **O que fazer na próxima sessão para expandir a galeria e o carrossel:**
   - [ ] **Subir os vídeos restantes do Google Drive** para o canal `@musicoapoioifscsje` — especialmente para popular a **Playlist dos Alunos do Projeto Músico de Apoio** (ensaios, oficinas e apresentações).
   - [ ] **Vídeos que estão no outro canal do mesmo Gmail (`hloliveira@gmail.com`):** lembrar que o YouTube não transfere vídeos individuais entre canais — escolher entre **(a)** reenviar no canal `@musicoapoioifscsje` (a partir do Drive/PC ou baixando do Studio) ou **(b)** mantê-los públicos no outro canal e apenas adicioná-los às playlists de `@musicoapoioifscsje` e ao catálogo do site.
   - [ ] **Links completos das Playlists (opcional):** quando as playlists (*Banda RAC & Roll* e *Alunos do Projeto*) estiverem prontas, enviar os links completos para incluir botões diretos na página `galeria.html`.
   - [ ] **Como adicionar novos itens em 1 minuto:** colocar novas fotos em `site-2027/assets/img/galeria/` e mandar os novos links do YouTube ao agente `maestro-web-musico-apoio` para converter em `.webp`, atualizar `scripts/galeria_dados.json`, rodar `python3 scripts/build_site.py`, publicar com Node 22 (`PATH=/home/humba/.nvm/versions/node/v22.23.2/bin:$PATH npx wrangler deploy`) e dar `git push`.

### 📌 Backlog Geral do Portal

- [x] **Publicação Oficial (Deploy):** Repositório GitHub público criado (`https://github.com/Humba-IFSC/musico-apoio-portal`) e publicado no Cloudflare (`https://musico-apoio-ifsc-sje.hloliveira.workers.dev`), 100% aberto e sem senha de acesso. ✅ CONCLUÍDO (21/11/2026; URL renomeada em 22/11/2026)
- [x] **Carrossel Multimídia & Galeria Inicial (`v3.6`):** Carrossel acessível (zero autoplay, YouTube sob demanda, Alto Contraste) implantado em `index.html`, `parcerias.html`, `projeto-rac-and-roll.html` e nova subpágina filtrável `galeria.html`, com 7 vídeos e 7 fotos `.webp` otimizadas. ✅ CONCLUÍDO — *em expansão contínua conforme novos vídeos/fotos forem enviados* (12/12/2026)
- [ ] **E-book Vol. 1 das Oficinas (3 Músicas) e Detalhamento Didático:** Publicar no portal (`apostilas.html` e `oficinas.html`) o E-book completo das oficinas (*Sangue Latino*, *La Bella Luna* e *Preta Pretinha* — Edição Inclusiva NAPNE + Oficina Avançada) e o detalhamento pedagógico das oficinas realizadas, aplicando a estratégia simplificada de conformidade LGPD/ECA abaixo.
- [ ] **Downloads de PDFs Públicos:** Adicionar na página `apostilas.html` e `tecnologia-social.html` os links de download das apostilas finais e do *Manual de Implementação* assim que revisados para difusão pública.
- [ ] **Expansão 2027:** Quando as novas iniciativas de 2027 deixarem de ser sigilosas, acionar o agente `maestro-web-musico-apoio` para criar as subpáginas dedicadas dentro do submenu **Projetos ▾** e atualizar a **Agenda 2027**.
- [ ] **Integração com o Portal Ensino IFSC:** Substituir ou redirecionar o antigo `musico-apoio/index.html` para o novo domínio público do portal após a publicação definitiva.
- [ ] **Fluxo de Trabalho com 11 Apps Android (Teoria & Prática):** Catálogo e fluxo de 5 etapas salvos em `musico-apoio/Dicas-e-Estudos/FLUXO_TRABALHO_APPS_TEORIA_PRATICA.md` (MuseScore, Ouvido Perfeito, BandLab, Chordbot Lite, Chordify, Clefs, Indaband, Moises, Musical Chord, Songsterr e iReal Pro), integrando Domínio Conceitual e Domínio Metodológico — próximo passo: aplicar a `fabrica-partituras-musico-apoio` nas demais músicas do repertório e avaliar seção de apps recomendados em `oficinas.html`/`apostilas.html`.
- [ ] **Oficinas 2027 — Trilha de Aprofundamento ("Subir a Régua"):** Sobre o mesmo fluxo da **Fábrica de Partituras** (partitura + tablatura + cifras + letra-guia + iReal Pro), incorporar módulos dedicados de **estudos de arpejos, fraseados, licks, grooves, melodias e solos**, voltados aos estudantes que quiserem aprofundar sua técnica e musicalidade nas oficinas de **2027**.
- [x] **Domínio Próprio Oficial (`https://musicodeapoio.mus.br`):** Registrado no Registro.br (`musicodeapoio.mus.br`), DNS migrado para Cloudflare (`maleah.ns.cloudflare.com` / `vasilii.ns.cloudflare.com`), vinculado em `wrangler.jsonc` (`musicodeapoio.mus.br` e `www.musicodeapoio.mus.br`) e validado ao vivo em **HTTP/2 200 + HTTPS**. ✅ CONCLUÍDO (12/12/2026)
- [ ] **Pós-ativação do Domínio:** Responder à Nadia (DIRCOM) solicitando a página-vitrine enxuta em `ifsc.edu.br/web/campus-sao-jose/musico-de-apoio` com link para `https://musicodeapoio.mus.br`, atualizar o link na descrição do YouTube (`@musicoapoioifscsje`) e regenerar o QR Code do `DOSSIE_EXECUTIVO_CAPTACAO_2027.pdf`.

### 🎬 Estratégia Simplificada para Divulgação do E-book, Oficinas e Vídeos 2026 (Menores · LGPD · ECA — Via Institucional)

1. **Enquadramento simples (por que não exige trâmite no CEPSH):** a submissão ao Comitê de Ética (CEPSH — Res. CNS nº 510/2016) aplica-se a *pesquisas científicas com coleta e análise de dados individuais de seres humanos* para publicação acadêmica. Já a **divulgação institucional, cultural e extensionista** de materiais didáticos, oficinas e apresentações artísticas públicas não é pesquisa com sujeitos e segue diretamente o regime do **ECA (Art. 17)**, da **LGPD (Art. 14)** e do **Termo de Autorização de Uso de Imagem e Voz** padrão do IFSC/DIRCOM.
2. **Faixa 1 — Publicação imediata (risco zero, sem exposição de imagem de menores):** publicar imediatamente no portal o E-book Vol. 1 das 3 músicas (*Sangue Latino*, *La Bella Luna* e *Preta Pretinha*), o detalhamento didático-pedagógico das oficinas e os vídeos já veiculados em canais oficiais do IFSC (como o *Aulão de Vestibular* no YouTube oficial do câmpus), incorporados via fachada `.video-facade` (sem `autoplay`).
3. **Faixa 2 — Vídeos de ensaios e apresentações com estudantes menores (caminho administrativo simples):** verificar com a Secretaria/Direção se já há autorização institucional de uso de imagem firmada na matrícula ou colher o **Termo Simples de Autorização de Uso de Imagem e Voz** assinado pelo responsável legal (menores de 18 anos) e pelo próprio discente (maiores), com finalidade estritamente cultural/extensionista de divulgação do projeto — mantendo a **vedação absoluta** de associar imagem ou nome a condição socioeconômica (IVS) ou atendimento no NAPNE.
4. **Faixa 3 — Alternativa imediata para trechos sem termo assinado + Direitos Autorais:** nos ensaios ou apresentações em que algum participante ainda não possua termo assinado, priorizar planos abertos de eventos públicos institucionais sem destaque individualizado, enquadramentos focados nos **instrumentos e mãos** (tutoriais práticos) ou aplicação pontual de **desfoque facial (blur)**; quanto aos direitos autorais das obras musicais (Lei nº 9.610/1998), não hospedar arquivos `.mp3`/`.mp4` de *covers* diretamente no Cloudflare (incorporar via YouTube com gestão automática de direitos ou link institucional).

---

## 🏛️ Estratégia Híbrida: Domínio Próprio (`.mus.br` / `.com.br`) + Página-Vitrine na DIRCOM/IFSC

### 1. Retorno Oficial da DIRCOM/IFSC (recebido antes de 12/12/2026)
- A DIRCOM (atendimento por Nadia) informou que projetos e grupos de pesquisa recebem páginas internas no portal Liferay do próprio câmpus (ex.: `ifsc.edu.br/web/campus-florianopolis/pecce`) com edição liberada à equipe, e que **não faz redirecionamento de endereço do IFSC para sites externos**.
- **Decisão estratégica (Modelo Híbrido):**
  1. **Domínio próprio + Hospedagem Gratuita (Cloudflare Workers):** registrar domínio próprio (R$ 40/ano no Registro.br, sem pagar servidor) para manter 100% da liberdade técnica (calculadoras científicas PVC/Domo 2V, Estúdio Digital Web Audio, carrossel acessível, Alto Contraste, Conforto Sensorial TEA e pipeline `build_site.py`).
  2. **Página-Vitrine Oficial no Portal do Câmpus São José (DIRCOM):** aceitar a criação de **1 página institucional enxuta** em `ifsc.edu.br/web/campus-sao-jose/musico-de-apoio` com o resumo oficial do projeto, Editais PROPPI/DAE, equipe e um link de acesso direto ao portal interativo externo (garantindo o selo oficial `.ifsc.edu.br` para editais e parlamentares).

### 2. Levantamento de Disponibilidade de Domínios (Verificado via RDAP Registro.br em 12/12/2026)
- `musicodeapoio.mus.br` — **LIVRE** *(recomendado: categoria oficial de Música do Registro.br, aceita CPF, R$ 40/ano, sem conotação comercial `.com`)*
- `musicoapoio.mus.br` — **LIVRE**
- `projetomusicodeapoio.mus.br` — **LIVRE**
- `musicodeapoio.com.br` — **LIVRE**
- `musicoapoio.com.br` — **LIVRE**
- `projetomusicodeapoio.com.br` — **LIVRE**

*(Evitar usar a sigla `ifsc` no domínio particular para manter conformidade com a Política de Marca da DIRCOM.)*

### 3. Passos de Ativação após Registro no Registro.br (~15 min)
1. Registrar o domínio escolhido no **[Registro.br](https://registro.br)** (R$ 40/ano).
1. Registrar o domínio escolhido no **[Registro.br](https://registro.br)** (R$ 40/ano).
2. Adicionar o domínio na conta gratuita do **Cloudflare** (onde o Worker `musico-apoio-ifsc-sje` já está ativo) e apontar os 2 Nameservers do Cloudflare no painel do Registro.br.
3. Vincular o domínio em **Workers & Pages → `musico-apoio-ifsc-sje` → Settings → Domains & Routes → Custom Domain** (HTTPS automático e gratuito).
4. Atualizar a URL na descrição do YouTube (`@musicoapoioifscsje`), na página-vitrine do IFSC e regenerar o QR Code do `DOSSIE_EXECUTIVO_CAPTACAO_2027.pdf`.

### 4. Rascunho Pronto de Resposta à Nadia (DIRCOM/IFSC)

> **Assunto:** Re: Solicitação de página institucional — Projeto de Pesquisa Músico de Apoio (Câmpus São José)
>
> Olá, Nadia, boa tarde! Muito obrigado pelo retorno e pelos exemplos.
>
> Compreendemos perfeitamente a política de não redirecionamento. Nesse sentido, gostaríamos de solicitar a criação de **uma página institucional inicial** para o **Projeto de Pesquisa Músico de Apoio** (Editais nº 12/2025 e nº 16/2026/PROPPI/DAE) dentro do portal do **Câmpus São José** (sugestão de endereço: `ifsc.edu.br/web/campus-sao-jose/musico-de-apoio`).
>
> A ideia é manter nessa página do câmpus a apresentação oficial do projeto, equipe, editais e objetivos, além de disponibilizar um link complementar para o portal interativo aberto do projeto (onde hospedamos calculadoras científicas em JavaScript e ferramentas digitais de apoio às oficinas musicais).
>
> **Menu lateral inicial solicitado:** apenas a página principal (*Início / Apresentação*).  
> **Servidores para acesso de edição:** Prof. Humberto Luz Oliveira (`humberto.oliveira@ifsc.edu.br` — confirmar e-mail institucional) e Prof. Jorge Luiz Pereira (coordenador do projeto).
>
> Agradecemos desde já pela atenção!
>
> Atenciosamente,  
> **Prof. Humberto Luz Oliveira**  
> IFSC — Câmpus São José

