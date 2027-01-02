# Arauto de Cartas — Regras gerais e das classes

Documento-fonte das regras, decidido por Vitor. **O código segue este documento**: mudou uma regra aqui, o código é atualizado a partir daqui. Vitor pode editar este documento e pedir a atualização do código com base nele.
Consultar junto com `GUIA-DO-CODIGO.md` (setores do código) e `IDENTIDADE.md` (padrão de design/som/animação).

## Base
- Cartas de Uno: vermelho = guerreiro ♥, amarelo = arma ⚔, verde = acampamento ⛺. Azuis fora por enquanto; +4 sem função.
- Minion = guerreiro + arma; guerreiro pode existir sem arma (barreira). Vida do jogador: 6. Golpe direto tira 1 (fundido tira 2).
- Campo: 3 slots de acampamento, 1 armadilha, 1 passiva 🌟. Máx. 5 corpos por lado, máx. 2 Repelir.
- Acampamento é capacidade total (soma das cartas), não é gasto. Minion custa ♥+⚔, guerreiro sem arma só ♥, Repelir o ♥ dele, recruta não ocupa, fundido ocupa a soma dos dois.
- Até 3 acampamentos por turno; substituição só com 3 slots ocupados.
- Minion convocado com arma entra em standby e ataca no próximo turno, mas bloqueia. Guerreiro já em campo ganhando arma ataca no mesmo turno.
- Compra 2 por turno; primeiro não compra no turno 1, segundo compra 3 no turno 1. Mão máx. 6 no fim do próprio turno.
- **Mulligan (2027-01-02):** mão inicial é sorteio puro de 6 (sem combo montado). Antes da primeira carta, trocar a mão inteira (mesmo tamanho): **até 3× no Aprendiz/Casual** da Campanha, **1× no Veterano/Lenda**, nos outros modos solo e no multiplayer. IA troca 1× sozinha se a mão não convoca minion. **Status da mão só no Aprendiz/Casual** (selo no meio da tela ~0,7s ao abrir o turno 1 e a cada mulligan): 🚫 Impossível (sem acampamento+guerreiro+arma cabendo, nem defesa), ⚠️ Fraca (não convoca minion, só Repelir/guerreiro sozinho), ✅ Boa (1 par completo = minion convocável), 🌟 Excelente (2 pares, ou par + Repelir/armadilha). Veterano/Lenda/multiplayer sem status.
- Deck zerado: −1 ♥ a cada turno encerrado (fadiga). Não reembaralha, exceto Loucura.
- Dano fica marcado. Regeneração 1 ♥/turno só na Campanha (e opção de teste).

## Combate
- Atacante escolhe o alvo; com corpo inimigo em campo não há golpe direto. Repelir obriga o golpe nele.
- Atacante não perde vida no combate normal. Excedente some, não vira direto (exceção: perfuração do fundido).
- Repelir: vermelho virado, provoca. Na revelação compara ♥ com ⚔: menor morre, maior mata o atacante, igual os dois morrem, sem dano marcado. Revelado vira só defesa: dano subtrai, não devolve. **Repelir já revelado aceita +2 vermelho direto** (+2 ♥ permanente, máx. 1 por corpo, não conta no espaço; virado não aceita — entregaria o valor) (2027-01-02).
- Aura pelo valor atual com buff: 7 raro, 8 épico, 9+ lendário. Lendário ⚔9+/♥9+ imune a Bloqueio amarelo/vermelho e a Volta — **exceção: Bloqueio verde ativa contra ele**, porque mira o acampamento, não o minion. Acampamento ⛺9+ imune a Bloqueio verde.

## Habilidades (12 por deck)
- +2 amarelo/vermelho/verde ×2, Bloqueio vermelho/amarelo/verde ×1 cada, Volta amarelo ×2, bola preta ×1.
- Bloqueio/Volta só na armadilha, nunca da mão. Trocar armadilha devolve a antiga pra mão.
- Bloqueio verde: **anula o ataque** (inclusive de lendário) e bane maior acampamento não-lendário; se não sustentar o campo, dono escolhe quem volta pra mão (**inclusive o lendário/fundido**); sem acampamento tudo volta pra mão. Só tendo acampamento lendário ⛺9+, não ativa. **Fundido que volta pra mão volta fundido** (2027-01-02): carta única ⚔/♥ somados, sem desmontar; baixar de novo paga o espaço total, em stand by, com perfuração/direto −2. Vale também sem acampamento e no estouro de espaço.
- Bloqueio amarelo: bane só a arma. Bloqueio vermelho: mata o minion completo.
- Volta amarelo: espinho — alvo sofre normalmente, atacante sofre o mesmo valor. Não ativa contra Repelir nem lendário (idem Bloqueio amarelo/vermelho).
- +2 passiva: 2 turnos pra todos (verde = +2 espaço; passiva não buffa Repelir). +2 direto: permanente, máx. 1 por minion (ataque OU vida), não conta no espaço; **+2 vermelho direto também vai num Repelir já revelado** (+2 ♥, máx. 1 por corpo). +2 verde direto empilha sem limite.
- Bola preta: passiva +1 em tudo por 6 turnos do dono (inclui Repelir), irremovível exceto oponente sacrificar a própria bola da mão. Direto: ⚔+1/♥+1 permanente, ou ⛺+1 em acampamento.

## Classes
- ⚔️ **Espadachim** — dado 4–6, cooldown 2: soldado escolhido ataca duas vezes.
- 🩺 **Médico** — dado 5–6, cooldown 3: revive a última tropa que caiu, arma cheia, só ♥1, prontidão, sem ocupar acampamento, dura 3 turnos. Descarte da mão não conta.
- 🔧 **Engenheiro** — sem dado, cooldown 2: funde dois minions somando ⚔/♥ com buffs, fusão cura (vida cheia da soma). Fundido perfura: excedente bate na vizinha, sem vizinha vaza 1 ponto no PV, contra Repelir não perfura. Direto do fundido tira 2. **Voltando pra mão (Bloqueio verde, sem acampamento ou espaço estourado), o fundido volta como carta única ⚔/♥ somados** (não vira 4 cartas, não força descarte); baixar de novo paga o **espaço total**, entra em stand by e mantém perfuração/direto −2. Descartar a carta fundida manda as cartas que a formam pro cemitério; Bloqueio amarelo desarma e desfaz a fusão.
- 🪓 **Berserker** — passivo (buff 2027-01-02): guerreiro completo (com arma) que toma dano e sobrevive ganha ⚔ igual ao dano e **contra-ataca com dano igual ao sofrido** (não é mais 1 fixo). **Fúria ao atacar:** guerreiro com arma que ataca e o alvo sobrevive (guerreiro/minion, sem arma ou Repelir já revelado) ganha **+1 ⚔** de fúria, se seguir vivo depois do contra-ataque; golpe que mata o alvo, golpe direto e ataque cancelado por Bloqueio não dão esse +1. Sem arma não ganha fúria nem devolve (fúria já ganha fica guardada se desarmado). Golpe letal não gera fúria. Dano de contra-ataque não gera fúria nem outro contra-ataque (sem loop). Flecha do Arqueiro e espinho do Volta geram fúria sem contra-ataque. Repelir não ganha fúria nem contra-ataca. Vale jogador, IA e multiplayer.
- 🏹 **Arqueiro** — **rola o dado todo turno, só 6 acerta**, cooldown 3 **só após acerto normal no dado**: 1 de dano direto no jogador, numa tropa inimiga **ou num Repelir inimigo — no virado a flecha revela a carta (flip) e subtrai 1 ♥, sem repelir nada** (estratégia pra ver o valor antes de atacar; revelado pela flecha, não repele mais, vira só defesa; no já revelado, só subtrai 1 ♥) (2027-01-02). (Nerf 2027-01-01: era 5–6.) **Anti-azar (2027-01-01, corrigido no mesmo dia):** 3 erros seguidos no dado (1–5 ×3; tudo que não é 6 é erro) disparam uma flecha **garantida BÔNUS** — **extra**: não substitui a rolagem, não bloqueia rolar e **não gera cooldown**; mas **só em tropa/Repelir inimigo, nunca direto no PV** (no Repelir virado também revela e tira 1 ♥). Sem tropa/Repelir inimigo na hora, fica **guardada até aparecer alvo** e o dado **continua rolando normalmente** nos turnos seguintes. Contador no cantinho do ícone (1/3, 2/3, 🎯) zera ao acertar no dado (a guardada some) ou ao disparar a garantida; vale jogador, IA e multiplayer (contador sincroniza).
- 📯 **Recrutador** — sem dado, 1×/turno, só com acampamento e vaga: drena 1 ponto de um acampamento e recruta soldado ⚔1/♥1 temporário em prontidão, que sai de campo no fim do turno.

## Modos
- Solo: Clássico sem classe, Herói 1 classe, Campanha.
- Campanha: 6 fases no Aprendiz/Casual (Espadachim → Médico → Engenheiro → Berserker → Arqueiro → Recrutador), vencer desbloqueia classe e emblema; **8 fases no Veterano/Lenda**, com os chefões finais **7 😈 Demônio** e **8 👼 Anjo** em sequência depois da 6. Dificuldades: 🌱 Aprendiz, 🧠 Casual, 🔥 Veterano, 💀 Lenda (jogador ♥1). Veterano/Lenda são a campanha principal: chefes com diálogos e trilha intensa. Veterano/Lenda só abrem zerando no Casual e são **campanha contínua em sequência**: a próxima luta só abre vencendo a anterior **naquela dificuldade** (progresso separado por dificuldade, fase vencida dá pra refazer) — e **todas as classes normais ficam liberadas** pra escolher antes de cada luta, pra todo mundo que zerou o Casual (usar lá não desbloqueia fora dali; Demônio/Anjo nunca são jogáveis pra jogador comum/convidado, só admin).
- **Tutorial do Aprendiz (2027-01-02):** dentro da partida, dicas curtas e dispensáveis, uma de cada vez, sem travar o jogo. Nas **2 primeiras partidas** no Aprendiz: funcionamento das **cartas** quando aparecem (acampamento = espaço, guerreiro+arma = minion, stand by, Repelir, armadilha Bloqueio/Volta, +2/bola preta, mão máx. 6, fadiga). Da **3ª partida em diante**: só tutorial das **classes** (a do chefe da fase e a do jogador, quando tiver). Contador de partidas do Aprendiz salvo na conta (convidado: só na sessão).
- **Deck do inimigo por dificuldade (2027-01-02):** Aprendiz = deck padrão; Casual e Lenda = deck otimizado da classe; **Veterano = deck da classe com a curva +1** (números mais altos em tudo, mesmas quantidades/habilidades) — pra forçar o jogador a montar deck próprio em vez de viver do padrão/da classe.
- **Nomes na partida (2027-01-02):** cabeçalho e registro mostram o **nome do chefe da fase/classe** no lugar de "IA média" (ex.: Sira, a Flecha Certeira, na fase 5 — qualquer dificuldade da Campanha e solo com classe; Clássico sem classe mantém o nome do nível da IA) e o **nome de usuário** do jogador no lugar de "Você" (convidado continua "Você"). Diálogos do chefe seguem só no Veterano/Lenda.
- **Plano futuro — Lenda multiclasse (anotado 2027-01-02, NÃO implementado):** depois de zerar a Campanha no Casual e fechar o balanceamento, os chefes da Lenda terão **2 classes contra 1 do jogador**.
- Multiplayer: Ranqueado (só conta, classe desbloqueada) e Arcade (tudo liberado; Multiclasses 2, Loucura 3 com acampamento fixo 30, cartas 9/9, deck infinito sem fadiga).
- Fundador 2026: quem criou conta até 31/12/2026 (Vitor, jheny e Mateus já entram) ganha o emblema exclusivo 🃏✦ Fundador 2026 — selecionável no Perfil, com selo dourado ao lado do nome no ranking e na partida. Depois de 2026 ninguém mais ganha; convidado não tem.
- Beta Tester: quem testou o jogo no começo (Vitor e Mateus) tem o emblema exclusivo 🧪 Beta Tester — selecionável no Perfil, com selo ao lado do nome no ranking, no perfil, no menu e na partida. Convidado não tem.
- Ranking global na nuvem: Ranqueado +25/−15; Campanha Veterano +5/fase, Lenda +10/fase, uma vez por fase+dificuldade. Tocar num nome do ranking abre o perfil do jogador (estatísticas de gameplay e emblemas). Pontos bônus 🎁 podem ser concedidos pelo admin e somam no total.


## Chefões finais (2027-01-02)

- **Regra permanente: a conta admin tem tudo liberado, inclusive tudo que
  for adicionado daqui em diante.** Demônio e Anjo são jogáveis só pelo
  admin; jogador comum e convidado não escolhem essas classes em nenhum
  modo (mas podem enfrentar o admin usando uma delas online).
- Cada chefão é **uma classe com 3 habilidades**, com animação e som
  próprios — mas usa **uma habilidade por turno** (ajuste de playtest
  2027-01-02): escolhe a melhor pro momento (chance × impacto), rola
  **1 dado** e no turno seguinte **não repete** a anterior. Com **♥2 ou
  menos**, tenta **duas** por turno (aí o turno seguinte só tem a
  terceira disponível). Vale pra IA e pro admin jogando com a classe
  (ele escolhe a habilidade na mesa). Isso **não** é o plano antigo de
  Lenda multiclasse (chefes 2 classes) — o chefão é uma classe só.
- **Jogador multiclasse no Veterano (2027-01-02):** só no 🔥 Veterano,
  nas fases 7 e 8, o jogador escolhe **duas classes** contra o chefão
  (cada uma com dado/cooldown próprios). Resto do Veterano e a Lenda
  inteira seguem com 1 classe.
- **Decks mistos multiclasse (2027-01-02):** **30 decks**, um pra cada
  combinação **ordenada** das 6 classes normais (6×5; a ordem importa —
  primeira = base ⅔ da receita, segunda = tempero ⅓ + assinatura).
  Na escolha de deck do multiclasse (Veterano fases 7–8 e Multiclasses
  do multiplayer) as opções são: **deck misto** da combinação, deck da
  primeira classe, deck padrão, deck personalizado e 🤖 deck automático
  (ajuste das duas classes). Receitas em `DECKS.md`.
- **😈 Demônio** (fase 7, penúltimo): 🩸 **Pacto de Sangue** 🎲5-6 —
  sacrifica um minion próprio, outro ganha **+3 ⚔ permanente**;
  🔥 **Chama do Inferno** 🎲6 — **1 de dano** em todos os minions inimigos
  completos; 👻 **Alma Roubada** 🎲4-6 — a última tropa inimiga caída
  volta do lado do Demônio com arma cheia e só **♥1**, em stand by, sem
  ocupar acampamento (se cair de novo, vai pro cemitério do Demônio).
  Cenário: mesa preta carvão, relâmpagos ocasionais, brasas neon
  vermelhas sutis nas bordas. Trilha eletrônica épica de ~3 min.
  Vencer: título+emblema **Matador de Demônios**. No fim, ele desiste
  reclamando — sem xingamento pesado (jogo de família).
- **👼 Anjo** (fase 8, final): ✨ **Bênção** 🎲4-6 — cura até **2 ♥** de
  um minion próprio (**não cura PV**); ⚖️ **Julgamento** 🎲6 — bane a
  arma do minion inimigo mais forte (guerreiro fica sem arma, em
  prontidão; vale até em lendário, é habilidade, não armadilha);
  🛡️ **Escudo de Luz** 🎲6, cooldown 2 — Repelir **♥5 virado grátis**,
  sem gastar carta e sem ocupar acampamento (conta nos limites de
  2 Repelir e 5 corpos; se perder o acampamento, dissipa, não volta pra
  mão). Cenário **branco limpo celestial**, dourado discreto, partículas
  de luz sutis nas bordas (refeito 2027-01-02: nada de fundo amarelado).
  Trilha épica com trompetes de ~3 min. Epíteto **o Guardião do Limiar**,
  fase **O limiar de luz** — textos pré-luta **não entregam o desfecho**
  da luta. Vencer: título+emblema **Lutou com Anjo** (referência a Jacó).
- Vencer chefão **não** desbloqueia a classe pra jogador comum. Pontos de
  ranking normais: +5 no Veterano, +10 na Lenda, uma vez por fase.
  Deck do chefão: receita própria de 31 cartas; Veterano com curva +1
  (teto ⛺8), Lenda com deck normal (jogador ♥1 × chefe ♥6).
