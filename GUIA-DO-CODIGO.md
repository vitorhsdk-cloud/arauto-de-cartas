# Arauto de Cartas — Guia do código

Documento de instrução para quem for programar o jogo: o assistente (para
localizar cada setor sem reler o arquivo inteiro e economizar tokens) e o
Vitor (para aprender a ler o código e saber onde cada coisa mora).

**O jogo inteiro é um arquivo só: `index.html`** (visual + telas + regras +
IA + sons + multiplayer). Não há outros arquivos de código. Dentro dele,
cada setor é marcado por um cabeçalho grande com número: procure por `§24`
ou pelo nome do setor (ex.: `COMBATE`) com Ctrl+F / busca no arquivo.
No topo do `index.html` há o mesmo mapa resumido.

> **Regra de manutenção:** mexeu num setor, confira se este guia continua
> verdade. Criou/moveu um setor, atualize o cabeçalho `§` no código, o mapa
> do topo do `index.html` e a tabela abaixo — na mesma edição.
> Este guia vive em dois lugares iguais (raiz do projeto e `assets/`);
> ao atualizar, atualize os dois.
>
> **Regra do log de atualizações (pedido do Vitor, 2027-01-02):** toda
> atualização publicada entra no sininho 🔔 do menu — entrada nova no topo
> do `CHANGELOG` (§19 do `index.html`, mais recente primeiro, linguagem
> simples), `GAME_VERSION` sobe um número (é o que acende o pontinho
> vermelho de quem não viu) e a mesma entrada é espelhada em
> `ATUALIZACOES.md` (raiz + `assets/`, iguais). Sem entrada no log, a
> atualização não está pronta.

---

## 1. Como usar este guia (protocolo rápido)

1. Identifique o pedido na tabela **"Quero mexer em…"** (§3 abaixo).
2. Vá direto ao setor `§` indicado: busque `§NN` no `index.html` e leia só
   aquele trecho (do cabeçalho até o próximo `§`).
3. Antes de editar, leia os comentários do setor — eles registram decisões
   e testes de balanceamento que não aparecem no código.
4. Mudou uma regra? Atualize **três lugares**: a lógica, o texto do registro
   (`log(...)`, §20) e a aba Regras (§08). Se a classe/deck mudou, também a
   descrição em `CLASSES`/`CLASS_DECKS` (§11) — é o texto que o jogador lê
   no `(?)`.
5. Confira as **regras que não podem quebrar** (§5) antes de publicar.

## 2. Mapa dos setores (na ordem do arquivo)

| § | Setor | O que mora lá | Nomes-chave para buscar |
|---|-------|---------------|--------------------------|
| 01 | Visual base | Cores, tema claro/escuro, topo e abas | `:root`, `--felt` |
| 02 | Visual da partida | Tela cheia, botão ☰, pausa, saturação do perigo (só vida baixa: 2 PV apagado, 1 PV quase cinza, fixo e sem pulsar; fadiga não mexe na cor) | `.pause-btn`, `body.in-game`, `.danger-mid`, `.danger-low` |
| 03 | Visual da mesa | Lados, acampamentos, slots de armadilha/passiva | `.table`, `.terrain`, `.trap-slot` |
| 04 | Visual do dado e cartas em campo | Dado 3D, minion, Repelir | `.die3d`, `.minion`, `.repel` |
| 05 | Visual dos controles e da mão | Avisos, botões, mão em leque | `.banner`, `.hand`, `.card` |
| 06 | Visual da aura e animações | Raro/épico/lendário, setas, carta grande, balão do chefe | `.aura-lendario`, `.big-reveal`, `.boss-bubble` |
| 07 | Visual dos painéis e menus | Deck, regras, ranking, perfil, editor, menu inicial, sala online | `.menu-overlay`, `.overlay` |
| 08 | Telas (HTML) | Esqueleto da página + texto fixo da aba Regras | `view-partida`, `view-deck`, `view-regras` |
| 10 | Estado e config | Números gerais e variáveis globais da partida | `settings`, `G`, `MP`, `menuOpen` |
| 11 | **Classes (definição) e decks (receitas)** | Nome/ícone/dado/cooldown/descrição de cada classe (6 jogáveis + Demônio/Anjo só do admin, 3 habilidades, 1 dado/turno sem repetir a anterior (2 com ♥2 ou menos)); receita do deck padrão e de cada classe | `CLASSES`, `CLASS_IDS`, `BOSS_CLASS_IDS`, `playableClassIds`, `DECK01`, `CLASS_DECKS` |
| 12 | **Campanha, chefes e diálogos** | 6 fases (Aprendiz/Casual) / 8 (Veterano/Lenda, com 😈 Demônio e 👼 Anjo), dificuldades, chefes com nome e falas, desbloqueios, títulos | `CAMPAIGN`, `campaignPhaseCount`, `CAMPAIGN_DIFFS`, `BOSSES`, `bossSay`, `SPECIAL_TITLES` |
| 13 | Perfil e decks personalizados | Emblema (Fundador 2026, Beta Tester, concedidos), aura neon, título, editor/importar receita (código ADC1), concessões/estatísticas salvas no perfil | `playerProfile`, `FOUNDER_EMBLEM`, `BETA_EMBLEM`, `isFounderAccount`, `isBetaAccount`, `sanitizeGrants`, `sanitizeStats`, `customDecks`, `encodeDeckCode` |
| 14 | Ranking, contas e nuvem | Pontos/tiers, login local, sincronização, ranking global clicável (popup de perfil/estatísticas) e painel administrativo | `RANK_TIERS`, `loadAccounts`, `SUPA_URL`, `sbRpc`, `grantFor`, `showPlayerProfile`, `adminMutate` |
| 15 | **Sons** | Efeitos por ação e por classe (WebAudio, sem arquivos de áudio) | `sfx(`, `attackSfx`, `chainRattle`, `metalRing` |
| 16 | **Trilhas** | Taverna, fases, trilhas intensas, perseguição da fadiga | `TRACKS`, `CAMPAIGN_TRACKS`, `CAMPAIGN_TRACKS_HARD`, `syncMusicMode` |
| 17 | Montagem de deck | Curvas de valores, pool de habilidades, embaralhar | `CURVES`, `SPECIAL_POOL`, `buildDeck`, `buildRecipeDeck` |
| 18 | Partida (início) | Nascer partida, compra, fadiga, mão inicial, dado de abertura | `newSide`, `draw`, `applyFatigue`, `startMatch` |
| 19 | Menus e telas | Abertura (convidado/conta), modos, escolha de classe, tela da Campanha, dado 3D de abertura, `(?)` de ajuda, sininho 🔔 de atualizações (log + pontinho de novidade) | `renderMenu`, `MODES`, `renderCampaign`, `runDiceStage`, `CHANGELOG`, `GAME_VERSION`, `bellBtnHTML` |
| 20 | **Registro e regras núcleo** | `log()` da partida; cálculo dos valores reais em campo; fim de jogo | `log(`, `effAtk`, `effLife`, `capacity`, `isLegendaryMonster`, `checkWin` |
| 21 | Repelir, armadilha e passiva | Defesa virada, Bloqueio/Volta, slot passivo (+2/bola preta), campo voltando pra mão | `setRepel`, `setTrap`, `setPassive`, `activateTrap`, `returnAllToHand` |
| 22 | **Animações e destaques** | Carta grande no centro, setas, ícones de evento — sem texto de ação (ver IDENTIDADE.md) | `bigReveal`, `eventBanner`, `enqueueEventFx`, `markFx` |
| 23 | Ações | Baixar/trocar acampamento, convocar (com/sem arma), +2 direto, encerrar turno | `playTerrain`, `summon`, `summonSolo`, `applyUpgrade`, `endMyTurn` |
| 24 | **Combate** | Escolha de alvo, dano, Volta/espinho, fúria do Berserker, perfuração do fundido, golpe direto | `playerAttack`, `resolveAttack`, `berserkerGain`, `applyVoltaReflect` |
| 25 | IA | Novato/média/agressiva: planos, defesa, armadilha, alvo, crenças sobre Repelir virado | `aiSmartChoosePlan`, `aiChooseTarget`, `aiRepelBelief`, `askBlock` |
| 26 | Dado 3D e render da mesa | Desenha a mesa inteira a cada mudança de estado | `dieHTML`, `render()`, `minionHTML`, `bannerHTML` |
| 27 | Deck builder e cliques | Aba Deck, menu de pausa, o que cada toque faz | `renderDeck`, `openPauseMenu`, `data-act` |
| 28 | **Lógica das classes** | Ativar a habilidade de cada classe em jogo | `reviveMonster`, `recruitSoldier`, `archerHit`, `fuseMonsters`, `swordsmanPick` |
| 29 | Multiplayer online | Salas por código (WebRTC/PeerJS), sincronização, heartbeat | `MP`, `mpCreateRoomWithMode`, `mpBroadcast`, `mpApplyState` |
| 30 | Início (boot) e PWA | O que roda ao abrir; instalar como app | `showMenu("auth")`, `serviceWorker` |

Não há §09 de propósito: §01–§08 é a parte "que se vê" (visual/telas) e
§10 em diante é a parte "que pensa" (JavaScript).

## 3. Quero mexer em… (atalho por pedido)

| Pedido típico | Ir para |
|---|---|
| Fortalecer/enfraquecer uma classe (dado, cooldown, efeito) | §11 `CLASSES` + §28 (lógica) |
| Mudar as cartas de um deck (valores/quantidades) | §11 `CLASS_DECKS`/`DECK01` |
| Mudar quantas habilidades vêm no deck (Bloqueio, +2, bola preta) | §17 `SPECIAL_POOL` |
| Vida inicial, compra por turno, limite de mão/campo/Repelir | §10 `settings` |
| Regra de combate (dano, excedente, golpe direto, lendário) | §20 (cálculos) + §24 (resolução) |
| Armadilha/Repelir/passiva se comportando diferente | §21 (+ §24 se for na hora do ataque) |
| IA mais esperta/burra, defendendo ou atacando diferente | §25 |
| Fases, ordem das classes, dificuldade da Campanha | §12 `CAMPAIGN`/`CAMPAIGN_DIFFS` |
| Nome, falas ou trilha de um chefe | §12 `BOSSES` (falas) + §16 `CAMPAIGN_TRACKS_HARD` (trilha) |
| Som de um golpe/ativação, som novo por classe | §15 `sfx`/`attackSfx` |
| Música de menu/fase/fadiga | §16 |
| Animação/destaque faltando (armadilha, Repelir, passiva…) | §22 `bigReveal`/`eventBanner` + CSS §06 |
| Saturação da tela na vida baixa (fadiga não dessatura nem pulsa) | CSS §02 `.danger-mid`/`.danger-low` + §19 `syncDangerFx` (chamado no `render()`, olha só o PV) |
| Cor, tamanho, posição de algo na mesa | CSS §03–§05; desenho em §26 `render()` |
| Texto de uma tela, menu, botão ou `(?)` | §19 (menus) / §26 (mesa) / §08 (Regras) |
| Emblema, aura, título, deck personalizado | §13 |
| Pontos, tiers, ranking, login, nuvem | §14 |
| Sala online, código, desconexão, sincronização | §29 |
| Texto do registro da partida | onde o fato acontece: busque o trecho e ajuste o `log(...)` junto (§20 explica o formato) |
| Publicar atualização (log do sininho 🔔) | §19 `CHANGELOG`/`GAME_VERSION` + `ATUALIZACOES.md` (raiz e `assets/`) — entrada no topo, versão sobe |
| Mulligan / status da mão inicial | §18 `openingHand`/`handStatus`/`mulliganLimit`/`showHandStatus`/`doMulligan` + botão em §26 `render()` + CSS §06 `.hand-status` |

## 4. Como o jogo funciona por dentro (resumo para ler o código)

- **Estado:** tudo da partida vive em `G` (§10): `G.me` e `G.ai` são os dois
  lados (no multiplayer, `G.ai` é o oponente humano). Cada lado tem mão,
  deck, cemitério por cor, acampamentos, minions, guerreiros sem arma,
  Repelir, armadilha, passiva, vida e classe(s).
- **Perigo na tela:** escala de cinza **somente pela vida baixa do
  jogador** (decisão do Vitor, reafirmada em 2027-01-01) — fadiga/deck
  zerado **não** dessatura nem pulsa a mesa (só trilha e aviso 🂠).
  `syncDangerFx()` (§19), chamado a cada `render()`, olha só o PV: liga
  `danger-mid` com 2 PV (cores apagadas, saturação ~50%) e `danger-low`
  com 1 PV (quase cinza, ~18%), fixos, sem animação repetindo; o CSS
  (§02) dessatura só a mesa, com transição gradual de ~3s. Menu/fim de
  jogo desligam. Não recolocar pulso de fadiga.
- **Render:** qualquer mudança chama `render()` (§26), que redesenha a mesa
  inteira a partir de `G`. Não se edita a tela na mão: muda-se o estado e
  chama-se `render()`. Se o HTML gerado for igual ao que já está na tela,
  o DOM **não** é recriado (anti-flicker: recriar reinicia animação e a
  mesa pisca) — o mesmo vale pro painel da sala online.
- **Turno:** preparação (§23: acampamento, convocação, armadilha, +2) →
  ataques (§24, um por minion pronto) → fim de turno (§23 `endMyTurn`:
  descarte até 6, fadiga, passiva gira o dado). A IA faz o mesmo caminho
  reusando as mesmas funções (§25 só decide).
- **Valores reais:** o número impresso na carta não é o valor em campo.
  Use sempre `effAtk(m)`/`effLife(m)` (minion), `capacity(t)` (acampamento)
  e `repelLife(side,r)` (Repelir) — eles somam +2 direto, bola preta e
  passiva (§20/§21). Aura e imunidade de lendário seguem o valor **atual**.
- **IA média/agressiva (§25):** `aiSmartChoosePlan` gera planos de descida
  e `aiSmartEvaluate` pontua cada um: defesa simulada contra o próximo
  turno do jogador + pressão de ataque (média = metade da escala da
  agressiva) + completar parcial premiado e guerreiro sozinho novo
  penalizado + crédito pelo golpe imediato de completar (ataca no mesmo
  turno). Não voltar a premiar parcial sem arma: era o bug em que a IA
  só baixava barreira de vida, nunca armava e descartava a arma órfã
  (`aiKeepScore` agora protege a carta que completa parcial em campo).
- **Registro:** `log(html, cls, pub)` (§20). O terceiro parâmetro é a versão
  pública para o multiplayer (esconde carta virada do oponente). O registro
  não aparece durante a partida; é copiado na tela de fim.
- **Multiplayer:** quem está no turno é dono do estado e transmite a mesa
  completa após cada ação, com versão e ack; heartbeat detecta atraso e
  pede reenvio (§29). Mesa pública idêntica à última não é retransmitida
  nem reaplicada/redesenhada (hash em `mpBroadcast`/`mpApplyState`), e
  reenvio de modo/classe com o mesmo `pickId` só confirma o ack — sem
  isso a tela piscava na sala e durante a partida. Log vindo do oponente
  é texto não confiável e passa por `sanitizeLogHtml`.
- **Persistência:** conta local, campanha e ranqueado salvam no aparelho
  (`localStorage`: `arauto-contas-v1`, `arauto-campanha-v1`,
  `arauto-ranqueado-v1`) e sincronizam com a nuvem Supabase (§14).
  Convidado não salva nada e tem tudo liberado.

## 5. Regras atuais que não podem quebrar (fotografia do balanceamento)

Base: vermelho = guerreiro ♥, amarelo = arma ⚔, verde = acampamento ⛺
(espaço total = soma dos acampamentos como estão). Minion custa ♥+⚔;
Repelir custa o ♥ dele. Vida 6, mão máx. 6 (excesso só no fim do próprio
turno), compra 2/turno (1º jogador não compra no turno 1; 2º compra 3),
campo máx. 5 corpos, Repelir máx. 2 por lado, deck zerado = −1 ♥ por turno
encerrado (fadiga, sem reembaralhar — exceção: Loucura). Regeneração de
1 ♥/turno só na Campanha (desligada no resto).

- **Mulligan + status da mão (2027-01-02):** mão inicial é sorteio puro
  de 6 (`openingHand` não monta mais combo). Antes da primeira carta
  (`!G.started`), botão Mulligan troca a mão inteira mantendo o tamanho
  (`doMulligan`): limite `mulliganLimit()` = **3× no Aprendiz/Casual**
  da Campanha, **1×** no Veterano/Lenda, outros solos e multiplayer;
  contador `G.mulligansUsed`. IA troca 1× em `startMatch` se
  `handStatus(G.ai).level<2`. **Status só no Aprendiz/Casual**
  (`handStatusVisible()`): `handStatus(side)` conta pares completos
  (acampamento+guerreiro+arma cabendo no espaço, busca exata) →
  Impossível (nem defende) / Fraca (só Repelir ou guerreiro sozinho) /
  Boa (1 par) / Excelente (2 pares ou par+Repelir/armadilha);
  `showHandStatus()` mostra o selo `.hand-status` no meio da tela por
  ~0,7s ao abrir o turno 1 (dado ganho em `startMatch`, segundo jogador
  em `startMyTurn`) e após cada mulligan. Veterano/Lenda/multiplayer
  nunca mostram status.

- **Armadilha** (1 por lado, trocar devolve a antiga pra mão): Bloqueio e
  Volta só ativam nela, respondendo a ataque. Verde **anula o ataque** e
  bane o maior acampamento **não-lendário** do atacante; se o campo não
  sustentar, o dono escolhe quem volta pra mão (inclusive o lendário);
  sem acampamento, tudo volta pra mão (soldado temporário se retira).
  Amarelo bane a arma e o guerreiro fica de prontidão. Vermelho mata o
  minion inteiro. Volta amarelo é espinho: o alvo sofre o golpe e o
  atacante sofre o mesmo valor (golpe no Repelir não gasta o Volta).
- **Lendário** (valor atual 9+ com buff): imune a Bloqueio amarelo/
  vermelho e a Volta — atacante ⚔9+/♥9+ não dispara essas armadilhas.
  **Exceção (2027-01-01): o Bloqueio verde ativa contra lendário**,
  porque mira o terreno, não o minion (`isGreenBlock`/
  `legendaryBlocksTrap` no §20; todos os portões de armadilha — solo,
  IA e multiplayer — passam por eles). Acampamento ⛺9+ não é banido
  pelo verde; só tendo acampamento lendário, o verde nem ativa. Aura:
  7 raro dourado, 8 épico azul, 9+ lendário roxo.
- **+2:** direto é permanente, máx. 1 por minion, não conta no espaço
  (verde no acampamento empilha sem limite); **+2 vermelho direto também
  vai num Repelir já revelado** (`r.upCards`, máx. 1 por corpo,
  `repelCanReceivePlus2`/`repelLife` somam; virado não aceita —
  entregaria o valor; `buryRepel`/`returnRepelToHand` mandam o +2 pro
  cemitério; IA média/agressiva planeja em `aiSmartEnhance` com fonte
  `existingRepel`, novata em `aiApplyUpgrade`; viaja no MP em
  `mpSanitizeSide`, público porque só existe revelado) (2027-01-02);
  no slot passivo vale pra todos por 2 turnos (passiva não buffa Repelir). **Bola preta** (1 por deck): passiva dá +1 em tudo por 6
  turnos do dono e só sai se o oponente sacrificar a dele; direta é
  ⚔+1/♥+1 permanente. Habilidades por deck: 12 (+2 e Volta em dobro,
  Bloqueio 1 de cada cor, bola preta).
- **Classes** (ordem da Campanha): ⚔️ Espadachim (dado 4–6, cooldown 2,
  soldado ataca 2×) · 🩺 Médico (5–6, cd 3, revive só a última tropa caída,
  arma cheia e ♥1, prontidão 3 turnos) · 🔧 Engenheiro (sem dado, cd 2,
  funde 2 minions curando; fundido perfura pra vizinha, sem vizinha vaza
  1 no PV, direto tira 2, contra Repelir não perfura; **voltando pra mão
  volta fundido como carta única** `type:"fused"` ⚔/♥ somados —
  `makeFusedHandCard`/`returnMonsterToHand` guardam o snapshot da fusão,
  `summonFused` baixa de novo pagando o espaço total em stand by;
  descartar desmonta pro cemitério em `toCemetery`; IA baixa a carta
  fundida em `aiBestCombo`/`aiSmartCandidates` kind `fused`) · 🪓 Berserker
  (passivo: guerreiro **com arma** que sobrevive ao dano ganha o valor como
  fúria permanente, contra-ataca igual ao dano sofrido e, atacando
  alvo que sobrevive, ganha +1 ⚔ de fúria (`berserkerAttackFury` em
  `resolveAttack`/`resolveRepel`; direto/cancelado/mata o alvo não dá);
  sem arma, nada) · 🏹 Arqueiro (rola todo
  turno, só 6 acerta, cd 3 só após acerto normal, 1 de dano direto, em
  tropa ou em Repelir — **flecha no Repelir virado revela a carta e
  subtrai 1 ♥, sem repelir nada** (`archerHit` marca `revealed`/
  `firstHitUsed`, `bigReveal` do flip; depois não repele mais; vale pra
  flecha normal e garantida, alvo em `foeArrowTargets`; IA sonda o
  virado em `aiUseOneClass`/`aiFireGuaranteedArrow` sem ler o valor
  real) (2027-01-02); anti-azar: 3 erros seguidos no dado → flecha
  garantida BÔNUS extra, sem gastar a rolagem e sem cooldown, só em
  tropa/Repelir, nunca direto no PV — sem alvo fica guardada e o dado
  continua rolando; acerto zera o contador
  `st.misses` em `newClassState`/`archerGuaranteed`/`archerBonusReady`,
  badge no ícone, sincroniza no MP via `mpSanitizeSide`; jogador escolhe a
  ordem bônus/rolagem em `archer-bonus-choice`, IA dispara o bônus antes de
  rolar em `aiFireGuaranteedArrow`) · 📯 Recrutador (sem dado/cooldown, 1×/turno: soldado
  ⚔1/♥1 temporário em prontidão que se retira no fim do turno, −1 num
  acampamento; só com acampamento e vaga no campo).
- **Campanha:** 6 fases desbloqueando classes/emblemas; dificuldades
  Aprendiz/Casual/Veterano/Lenda (Veterano/Lenda só após zerar no Casual;
  neles os chefes têm diálogos e trilha intensa própria).
  **Tutorial do Aprendiz** (`tutorialTick`/`TUTORIAL_CARD_TIPS`/
  `TUTORIAL_CLASS_TIPS`, §12; roda a cada `render()`): contador em
  `campaignProgress.aprendizMatches` (viaja no JSON da campanha da
  conta/nuvem; convidado só na sessão), sobe em `beginCampaignPhase`;
  partidas 1–2 = dicas das cartas por condição da mesa
  (`tutorialCardReady`), da 3ª em diante só as classes (chefe da fase +
  jogador). Dica `.tut-tip` dispensável (`data-act="tut-ok"`), uma de
  cada vez, sem bloquear a mesa.
  **Deck do inimigo** (`campaignEnemyDeckKind`): Aprendiz `deck01`,
  Casual/Lenda `class`, **Veterano `veteran`** = `VETERAN_DECKS` (§11,
  curva +1 com teto ⛺8) via `deckRecipe("veteran",cls)`.
  **Nomes na partida**: `myMatchName()` (conta ou "Você"),
  `bossForClass()`/`foeBossDisplay()` (chefe da fase/classe em qualquer
  dificuldade e no solo com classe) — `G.me.name`/`G.ai.name` nascem
  com esses nomes em `startMatch` (classe do inimigo resolvida uma vez
  só) e o registro usa os nomes; `currentBoss()` segue sendo só quem
  **fala** (Veterano/Lenda).
- **Fundador 2026:** emblema exclusivo `fundador2026` de quem começou em
  2026 — conta com `createdAt` até 31/12/2026 (salvo local e no `data` da
  nuvem) ou lista conhecida sem data salva (`FOUNDER_KNOWN`: vitor, jheny,
  mateus). Selecionável no Perfil como os emblemas da Campanha (convidado
  não tem) e selo dourado fixo ao lado do nome no ranking e na partida
  (`founderTagHTML`, viaja no payload do multiplayer como `founder`).
  Fundador sem emblema escolhido entra com ele equipado.
- **Beta Tester:** emblema exclusivo `betatester` de quem testou no começo
  (lista conhecida: vitor, mateus/matheus), mesmo desenho do Fundador:
  selecionável no Perfil, selo ao lado do nome (ranking/perfil/menu/partida),
  convidado não tem. `BETA_EMBLEM`, `isBetaAccount`, `betaTagHTML` (§13).
- **Conta admin (acesso restrito):** desenvolvedor com tudo liberado sem fingir
  progresso — `isAdmin()`/`allUnlocked()` abrem Campanha (fases e
  dificuldades), classes, emblemas, títulos e multiplayer. Painel
  administrativo dentro do jogo (menu principal/Perfil, só pro admin):
  lista todos os usuários do ranking, tocar abre a gestão (dar/remover
  emblema, dar título da Campanha ou customizado, ajustar pontos bônus
  🎁) e botões de teste (atalhos, sincronizar, +25 pts, zerar/liberar
  progresso da própria conta). As concessões moram em
  `playerProfile.grants` da conta admin e sincronizam na nuvem com ela;
  todo aparelho lê as concessões da linha `admin` ao buscar o ranking
  (`cloudGrants`/`effectiveGrants`/`grantFor`, §14) e aplica no jogador —
  emblema concedido libera no Perfil dele, título aparece embaixo do nome
  e o bônus soma no total. Remover grava tombstone (`removed:true`) pra
  vencer cópia antiga da nuvem. Se já existir `admin` na nuvem com outra
  senha, entra local e o painel avisa que não sincroniza.
- **Mod menu do admin na partida (2027-01-02):** botão discreto no menu
  ☰, só pra conta admin e só em partida solo (multiplayer fora). Painel
  com interruptores liga/desliga — ♻️ deck infinito (cemitério reembaralha,
  sem fadiga), 🎲 dado sempre acerta (6), ⏳ sem
  cooldown (nem limite de 1×/turno; chefão: libera também a trava de
  não repetir a habilidade do turno anterior) e 👁 revelar mão/armadilha/Repelir do
  oponente — e ações de teste (comprar 2, vida cheia, **restaurar a
  vida dos minions próprios** zerando o dano marcado, **+1 ♥ permanente
  nos minions próprios** via `extraLife`, tropas prontas, vencer com
  confirmação; Anjo da fase 8 continua aceitando em ♥1).
  Estado em `modMenu`/`modActive` (§10), painel `renderModMenu` (§27);
  cada uso entra no registro com 🛠. Ferramenta nova de teste nasce aqui.
- **Deck automático:** ver DECKS.md; código em §13
  (`generateAutoDeck`, `autoDeckSuggestion`, `renderAutoDeck`), entradas
  em Meus decks e nas telas de escolha de deck.
- **Perfil no ranking + estatísticas:** tocar num nome do ranking abre
  `showPlayerProfile` (posição/patente/pontos, partidas/vitórias/
  aproveitamento, campanha por dificuldade, classes desbloqueadas e mais
  usadas, histórico recente, emblemas). Estatísticas novas contam em
  `playerProfile.stats` via `recordStats` no fim de toda partida da conta
  (solo/campanha/online, classe usada, turnos); a busca do ranking traz
  `campaign`/`history`/`stats` da nuvem (com fallback pra busca simples).
- **Veterano/Lenda em sequência (2027-01-02):** campanha contínua igual ao
  Casual — `campaignPlayable(i,diffId)`/`campaignSequentialDiff` (§12): no
  Veterano/Lenda a fase só abre vencendo a anterior **naquela dificuldade**
  (`diffBeaten`, progresso separado; vencida dá pra refazer; convidado/admin
  seguem com tudo aberto). Na escolha de classe dessas dificuldades **todas
  as classes estão liberadas pra todo mundo** que zerou o Casual (gate
  desligado em `renderCampaignClassPick`, aleatória entre todas, validação
  em `beginCampaignPhase`) — usar lá não desbloqueia classe/emblema fora
  dali. Aprendiz/Casual inalterados.
- **Multiplayer:** Ranqueado (só conta, classes da Campanha, +25/−15) e
  Arcade tudo liberado (1 classe; Multiclasses 2; Loucura 3, acampamento
  fixo 30, cartas 9/9, deck infinito sem fadiga).

Balanceamento medido em simulações IA×IA (última rodada registrada):
Arqueiro ~57% (pós-nerf 2027-01-01: só 6 + bônus anti-azar + cd 3) · Recrutador ~55–58% · Médico ~49–53% · Espadachim
~43–46% · Berserker ~50% (buff 2027-01-02: fúria ao atacar + contra-ataque igual ao dano, variante C 49,8% em 2.000 partidas) · Engenheiro
~33% (o mais fraco: fundir troca 2 corpos por 1 e acontece ~0,4×/partida).
Ao rebalancear, compare com esses números e registre o resultado no
comentário do setor mexido.

## 6. Armadilhas conhecidas ao editar

- **Comentário multilinha:** vários cabeçalhos antigos continuam nas linhas
  seguintes e só fecham depois. Ao inserir banner novo, insira **antes** do
  comentário existente — nunca feche um comentário no meio (quebra o JS).
- **Carta virada é segredo:** Repelir/armadilha do oponente não podem vazar
  no render, no log público nem na estimativa da IA (§25 usa crenças, não o
  valor real).
- **Dado 3D:** só na vida do jogador e na duração da passiva; minion/Repelir
  não têm dado (decisão de design para não bagunçar a mesa).
- **Sons/trilhas são sintetizados** (WebAudio): não há arquivos de áudio;
  som novo = receita nova em `sfx` (§15), trilha nova = notas em §16.
- **WebRTC:** não conecta entre aparelhos no mesmo Wi-Fi em alguns casos
  (um no 5G, outro no Wi-Fi funciona) — limitação conhecida, não mexer sem
  testar com dois aparelhos.
- **Publicação:** o jogo também vive fora daqui (repo
  `vitorhsdk-cloud/arauto-de-cartas`, site `arauto-de-cartas.vercel.app`,
  PWA instalável). Mudança de regra precisa ir para os dois lugares.

## 7. Glossário rápido (para quem está aprendendo a programar)

- **Função** (`function nome(){...}`): uma receita com nome; o jogo chama
  pelo nome quando precisa (ex.: `render()` redesenha a mesa).
- **Variável** (`var G`): uma caixa com nome que guarda um valor/estado.
- **Objeto** (`CLASSES = { medic: {...}, ... }`): uma ficha com campos;
  é assim que classes, decks, chefes e trilhas são descritos.
- **CSS** (§01–§07): só aparência — cores, tamanhos, posições, animações.
  Não muda regra nenhuma.
- **HTML** (§08): o esqueleto das telas. **JavaScript** (§10–§30): o cérebro.
- **Render**: desenhar a tela a partir do estado. Estado certo + `render()`
  = tela certa.
- **Log/registro**: o texto cronológico da partida que o Vitor cola na
  conversa para analisar; cada fato importante tem um `log(...)`.


## Chefões finais — Demônio e Anjo (2027-01-02)

- **Regra permanente (pedido do Vitor): a conta admin tem TUDO liberado —
  inclusive tudo que for adicionado daqui em diante.** Toda novidade
  (classe, fase, emblema, título, modo) nasce acessível pro admin sem
  precisar desbloquear. Classes de chefão (Demônio/Anjo) são jogáveis
  **só** pelo admin: jogador comum e convidado nunca escolhem
  (`playableClassIds()`, `isClassUnlocked()`), mas enfrentam o admin
  usando uma delas no multiplayer (o estado sincroniza normalmente).
- Fases 7 (😈 Demônio) e 8 (👼 Anjo) só existem no Veterano/Lenda, em
  sequência depois da 6 (`campaignPhaseCount(diff)` = 6 ou 8;
  `campaignPlayable` barra 7/8 fora do Veterano/Lenda até pro admin).
  Progresso salvo guarda 8 posições; posições 7/8 do Aprendiz/Casual são
  ignoradas na normalização. Título de zerar Aprendiz/Casual = 6 fases;
  Veterano/Lenda = 8. Abrir Veterano/Lenda = zerar as 6 do Casual.
- Cada chefão: 1 classe, 3 habilidades, **1 tentativa/turno** sem
  repetir a do turno anterior, **2 com ♥2 ou menos** (`abilities` em
  `CLASSES`; estado `lastBossAbilities`/`bossUsedThisTurn` girado no
  `tickClass`, viaja no MP via `sanitizeBossAbilityIds`; disponibilidade
  em `bossAvailableAbilities`/`bossAbilityBlocked`, contagem em
  `bossRollsFor`). IA escolhe por valor esperado (impacto × chance) em
  `aiPickBossAbility`/`aiBossAbilityScore` dentro de `aiUseOneClass`;
  jogador admin escolhe na mesa (`classPending` `boss-choose` →
  `rollMyBossAbility` → `runBossDice` → `advanceBossQueue`, que reabre
  a escolha se sobrou a segunda rolagem). Sem alvo válido a IA "queima"
  a habilidade de menor valor futuro pra preservar as boas. Demônio: Pacto 🎲5-6 (sacrifica minion, outro
  +3 ⚔ via `extraAtk`), Chama 🎲6 (1 dano em minions inimigos completos),
  Alma 🎲4-6 (última tropa inimiga caída volta ♥1, stand by, sem
  acampamento, `soulStolen`). Anjo: Bênção 🎲4-6 (cura até 2 ♥ de minion,
  nunca PV), Julgamento 🎲6 (bane arma do mais forte via
  `disarmMonster`), Escudo 🎲6 cooldown 2 (Repelir ♥5 sintético
  `lightShield`: grátis, sem espaço, não volta pra mão nem vai ao
  cemitério; cooldown em `abilityCooldowns.shield`).
- Anjo não morre: `checkWin` encerra em ♥1 com fala de reconhecimento.
  Demônio desiste reclamando (sem xingamento pesado). Diálogos completos
  em `BOSSES[6]`/`BOSSES[7]`.
- Recompensa: título+emblema `demonSlayer` (Matador de Demônios) e
  `angelWrestler` (Lutou com Anjo) via `SPECIAL_TITLES` — Perfil, popups,
  ranking, perfil de outro jogador e painel admin. Vencer NÃO desbloqueia
  a classe pra jogador comum. Pontos: +5 Veterano / +10 Lenda por fase,
  uma vez.
- **Jogador multiclasse no Veterano (2027-01-02):** só Veterano fases
  7-8 o jogador escolhe **2 classes** (`campaignClassCount(phase,diff)`;
  escolha em `renderCampaignClassPick` com `campaignPickedClasses`,
  desfazer e aleatória que completa; `campaignDeckPick.classes` →
  `beginCampaignPhase(...,classes)` → `playerClasses` → `startMatch`
  `setSideClasses`). Resto do Veterano e Lenda: 1 classe.
- **Decks mistos multiclasse (2027-01-02):** `MIXED_DECKS` (§11) com os
  **30 decks ordenados** das 6 classes normais (kind
  `mixed:primeira>segunda`, `mixedDeckKind`/`parseMixedDeckKind`;
  `deckRecipe` resolve misto/classe/padrão/personalizado/veterano num
  lugar só). Campanha: `renderCampaignDeckPick` mostra misto (topo),
  classe, padrão, personalizado e 🤖 automático quando há 2 classes;
  `beginCampaignPhase` só aceita o misto que casa com a ordem escolhida.
  Multiplayer Multiclasses: `mpChooseClass` **não** marca pronto com as
  2 classes — abre `mpDeckPickHTML` na sala e `mpChooseDeck` marca
  pronto (pickId novo, `deckTotal` viaja com ack); `mpDeckRecipe` usa
  `MP.myDeckKind`. Personalizado/automático na sala usam contexto `mp`
  (`showMpCustomPopup`, `saveCustomDeck`/`autoDeckBack`/`deckEditorBack`/
  `deckImportBack`); `renderMpRoomPanel` não redesenha com modal aberto.
  Automático soma o ajuste das duas classes
  (`generateAutoDeck(...,cls2)`); criar personalizado no multiclasse
  nasce da receita do misto. Receitas em `DECKS.md`.
- Cenário: `body.boss-demon` (mesa preta carvão, relâmpagos, brasas neon
  vermelhas nas bordas) e `body.boss-angel` (**branco limpo** celestial,
  dourado discreto, partículas sutis — refeito 2027-01-02, sem fundo
  amarelado; epíteto o Guardião do Limiar, fase O limiar de luz, textos
  pré-luta sem entregar o desfecho), via `syncBossScene()` +
  `.boss-scene` no render — sempre sutil, nunca no centro,
  `pointer-events:none`, respeita `prefers-reduced-motion`.
- Cabeçalho da mesa no celular (≤640px): duas linhas — avatar +
  nome/título + classe(s) + vida, contadores centralizados embaixo
  (`.side-head` flex-wrap + `.counts` flex 100%); nome/título com teto
  em vw e reticências só em nome muito longo.
- Música: trilhas épicas ~3 min geradas por seções (`buildEpicTrack`:
  Demônio eletrônica pesada, Anjo com trompetes/metais), agendadas em
  janelas de ~12s em `playCampaignSegment(phase,start,offset)` — nunca
  milhares de osciladores de uma vez. Fadiga corta e volta pra trilha.
- Animações/sons por habilidade: `abilityFx` + `sfx` `pact`,
  `hellFlame`, `soulSteal`, `blessing`, `judgment`, `lightShield`;
  eventos remotos reconhecidos em `mpShowRemoteEvents`.
