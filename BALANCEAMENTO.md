# Arauto de Cartas — Balanceamento

Histórico dos testes e ajustes. Antes de nerfar/buffar, ler aqui pra não repetir o que já falhou.
Método: simulação classe vs classe, IA média × IA média, deck da classe, 200 partidas por confronto (6.000 no total), conferida com partidas reais de Vitor.

## Estado atual (2026-12-31, antes dos ajustes de 2027-01-01)
Arqueiro 70% · Recrutador 58% · Médico 53% · Espadachim 46% · Berserker 41% · Engenheiro 33%.
Ajustes de 2027-01-01 (deck B do Berserker + nerf do Arqueiro, abaixo) ainda sem rodada completa nova — conferir na próxima simulação.

## Histórico
- **Recrutador dominava (87%)**: corpo grátis todo turno bloqueando e enchendo o campo. Cooldown 1 + dreno 1 caiu pra 70%. Sem cooldown + dreno 2 voltou a 87% (dreno não compensa). Solução de Vitor: recruta **temporário** que ataca e sai no fim do turno, dreno 1 → 54%, depois 58%. Não voltar a recruta permanente.
- **Médico revive com ♥1** (era vida cheia): 52–53%, no ponto. Deck com curva alta travava a mão; baixar pares pra ⛺8,6 médio resolveu.
- **+2 direto máx. 1 por minion**: empilhar +2+2 criava lendário imune no turno 5.
- **Engenheiro fraco (14% → 33%)**: deck +1 acampamento, fusão sem standby se ambos prontos, dado 3–6, fusão cura, direto −2, vazamento pro PV, fusão sem dado. Cada passo subiu pouco; gargalo é montar 2 minions vivos e trocar 2 corpos por 1. Fusão acontece ~0,4×/partida na IA média.
- **Berserker**: contra-ataque com ⚔ inteiro era forte demais e guerreiro sem arma devolvendo golpe estava errado. Correção: sem arma sem fúria/devolução, contra de só 1 de dano → 56% pra 41%.
- **Espadachim**: deck 7 guerreiros/7 armas subiu pouco (35% → 46% com os outros ajustes).
- **Arqueiro** segue o mais forte (65–70%): próximo candidato a ajuste se Vitor quiser.
- **Deck padrão pra qualquer classe (2026-12-31)**: era ⛺5,6,7,7,7 · ♥/⚔ 3,3,4,4,5,5,6 — ponto fraco com Berserker (guerreiro ♥3 morria antes da fúria), Recrutador (só 5 acampamentos pra drenar) e Arqueiro (Repelir baixo). Virou ⛺5,6,6,7,7,7 · ♥3,4,4,4,5,5,6 · ⚔3,4,4,5,5,6: trocou 1 arma baixa por 1 acampamento e subiu um ♥3→♥4, **sem aumentar o poder total** (corpo 60→58, espaço máx segue ⛺21) pra não dominar nenhum deck de classe — cada um segue melhor na especialidade dele. Ajuste por análise de receita, ainda sem rodada nova de simulação; conferir na próxima.
- Ritmo saudável: ~12 turnos, maioria decidida no golpe direto, primeiro jogador perto de 50%.
- **Fundido volta fundido pra mão (2027-01-02, decisão de Vitor)**: Bloqueio verde/sem acampamento/espaço estourado não desmonta mais a fusão em 4 cartas (perda grande + descarte forçado) — volta como carta única ⚔/♥ somados e baixa de novo pagando o espaço total, em stand by, com perfuração/direto −2. Buff direto no Engenheiro (o counter verde continua anulando o ataque e banindo o acampamento, mas não apaga a fusão). Sem simulação nova ainda — conferir na próxima rodada se o Engenheiro sobe demais.
- **Bloqueio verde contra lendário (2027-01-01, decisão de Vitor)**: lendário cedo (ex.: fundido ⚔10 no turno 3) não tinha counter — Repelir máx. ♥6 e armadilha imune. Agora o verde ativa contra lendário porque mira o acampamento: anula o ataque, bane o maior acampamento não-lendário e, se não couber, o dono escolhe quem volta pra mão (inclusive o lendário/fundido). Amarelo/vermelho/Volta seguem sem ativar. Sem rodada nova de simulação ainda — conferir efeito em Engenheiro (fundido lendário) e Arqueiro na próxima.
- **Berserker, deck variante B (2027-01-01, aprovado por Vitor)**: teste de 1.000 partidas, IA casual — Berserker 44,8% geral (13,3 turnos em média; 🔧 61% · ⚔️ 51% · 🩺 42% · 📯 39% · 🏹 23%, o pior confronto). Variante com mais arma e menos guerreiro/acampamento **piorou pra 35%** — o problema não é arma fraca, é Arqueiro/Recrutador não deixarem ele apanhar e sobreviver pra gerar fúria; não repetir. Três variantes, 1.000 partidas cada (atual refeito nas mesmas seeds: 43%): A (+guerreiro ♥6, −arma) 44,9% · **B (+acampamento ⛺7, −arma ⚔3) 45,4%** · C (os dois) 45,1%. B foi a única a melhorar contra Arqueiro (21%→25%) e Médico (39%→49%) sem perder do Engenheiro. Ganho pequeno, dentro da margem — gargalo segue o matchup com Arqueiro. Aplicada a B: ⛺6,7,7,8,6,7 · ♥6,6,5,6,5,6,4 · ⚔4,3,4,3,4,5 (31 cartas).
- **Nerf do Arqueiro (2027-01-01, decisão de Vitor)**: era a classe mais forte (~70%) ativando no dado 5–6 com cooldown 2. Agora ativa **só no 6**, cooldown 2 mantido — chance por tentativa cai de 2/6 pra 1/6. Comparativo 1.000 partidas cada (IA casual): antigo 5–6 cd2 **66%** geral · 5–6 cd3 **61,4%** · **só 6 cd2 56,5%** (Berserker 64% · Espadachim 64% · Engenheiro 61% · Médico 52% · Recrutador 44%). Vitor escolheu **só 6 cd2**.
- **Flecha garantida anti-azar (2027-01-01, decisão de Vitor)**: com só 6, sequência de azar desanima. Primeira versão: após 3 erros seguidos, a próxima flecha era garantida (sem dado, só em tropa, nunca direto no PV), substituindo a rolagem e entrando no cooldown 2 — simulação 1.000 partidas deu **52,7%** (abaixo dos 56,5% sem ela: disparava ~1,6×/partida, mas cobrava cooldown e perdia a chance de fechar direto no PV). **Correção de Vitor no mesmo dia**: ele **rola o dado todo turno** (só 6 acerta; cooldown 2 só após acerto normal) e a garantida é **BÔNUS extra** — não substitui a rolagem, não bloqueia rolar, **não gera cooldown**, só em tropa; sem tropa inimiga fica guardada até aparecer tropa, com o dado rolando normalmente; acerto no dado zera o contador. Simulação da versão bônus (1.000 partidas, IA casual): **59,9%** geral (Berserker 68% · Engenheiro 67% · Médico 58% · Recrutador 57% · Espadachim 56%) — a garantida dispara ~2,2×/partida, porque errar 3 seguidos no só-6 é o normal, não azar. Anti-azar cumpre, mas empurra pra cima.
- **Cooldown do Arqueiro 2 → 3 (2027-01-01, decisão de Vitor)**: pra segurar o bônus sem tirar o anti-azar, o cooldown após acerto normal no dado subiu pra **3 turnos** (dado só 6 e flecha garantida bônus sem cooldown inalterados). Simulação 1.000 partidas, IA casual: **57,2%** geral (Engenheiro 67% · Berserker 62% · Espadachim 56% · Recrutador 55% · Médico 53%) — nível do só-6 sem bônus (56,5%), mantendo o conforto anti-azar. Aplicado.
- **Bug da IA média: só barreira sem arma (2027-01-01, partida real de Vitor)**: a Sira (Arqueiro, Campanha fase 5) passou a partida baixando guerreiro sozinho ♥6/♥3/♥4 e descartando as armas — nunca armou ninguém; venceu só por fadiga. Causa não era o deck: a avaliação (`aiSmartEvaluate`) premiava parcial sem arma (`partialsLeft*0.8` — baixar solo somava, completar subtraía), a média não tinha termo de pressão/ataque (só a agressiva tinha) e o descarte (`aiKeepScore`) jogava fora a arma órfã. Correção sem mexer em deck: bônus invertido (solo novo −0,8, completar +0,8), pressão também na média em metade da escala da agressiva, crédito pelo golpe imediato de completar parcial (mata ameaça ou golpe direto; com Repelir, só derrubar/lascar a defesa) e +3 no `aiKeepScore` pra carta que completa parcial em campo cabendo no espaço (arma ou guerreiro, simétrico). Teste de cenário com as funções reais: completa e mata a ameaça, convoca minion em vez de solo, não descarta a arma que completa — 40/40 cenários de parcial+arma e só-barreira raro (~5%) em 600 mãos aleatórias. **Efeito colateral esperado: IA média mais forte no geral** (arma e ataca de verdade) — os percentuais das simulações anteriores foram medidos com a IA capenga; re-simular antes de qualquer nerf/buff novo, principalmente Arqueiro.
- **Re-simulação com a IA média corrigida + deck do Arqueiro V1 (2027-01-02, decisão de Vitor)**: com a IA que arma e ataca, o ranking virou (6.000 partidas): Arqueiro **70%** · Médico 57% · Berserker 46% · Espadachim 46% · Recrutador **44%** (era 58% — o recruta temporário só rendia contra IA passiva) · Engenheiro 37%. Nerf escolhido: **mexer no deck, não na flecha** (só 6/cd 3/bônus anti-azar já no limite da identidade) — o problema era o corpo: 8 guerreiros altos seguravam a mesa tempo demais pra flecha decidir. Teste 5.000 partidas cada: atual **72%** · **V1 (♥6,5,6,4,5,6,3,5 → ♥5,5,5,4,5,4,3,5) 63%** · V2 (curva ainda menor) **59%**. Baixar só o ♥ equilibra Espadachim/Médico, mas Engenheiro/Berserker/Recrutador seguem em 63–65% contra ele. Vitor manteve a **V1 (63%)** como passo parcial, sem somar outra alavanca (ex.: menos acampamento) por enquanto. Aplicada: ⛺6,7,7,6,7 · ♥5,5,5,4,5,4,3,5 · ⚔4,5,4,5,3,6 (31 cartas).
- **Buff do Berserker, variante C (2027-01-02, decisão de Vitor)**: a fúria dependia do oponente bater e não matar — quem joga bem não bate ou mata de uma vez (46% na re-simulação com a IA corrigida). Teste de 2.000 partidas por variante: atual **47,5%** · fúria ao atacar sozinha (+1 ⚔ se o alvo sobrevive) **47,5%** · contra-ataque igual ao dano sofrido (era 1 fixo) **49,8%** · **as duas juntas 49,8%**. Vitor aplicou as duas (identidade > número: a fúria ao atacar não moveu o percentual, mas dá presença ativa). Mantido: só com arma, golpe letal sem fúria, sem loop entre Berserkers, fúria guardada se desarmado. Não repetir contra-ataque com ⚔ inteiro (era forte demais, ver histórico) — igual ao dano sofrido é outra conta.
- **Decks altos do Veterano + tutorial do Aprendiz (2027-01-02, decisão de Vitor)**: no Veterano o chefe entra com o deck da classe com a **curva +1** em cada carta numérica (teto ⛺8; 31 cartas, mesmas habilidades) pra forçar o jogador a sair do deck padrão/da classe e montar o próprio. Casual/Lenda seguem com o deck da classe, Aprendiz com o padrão. **Ainda sem simulação dedicada** — conferir no playtest se o +1 geral não passa do ponto (espaço máx do chefe sobe pra ~⛺23–24 contra ⛺21 do padrão). No Aprendiz, tutorial dentro da partida: 2 primeiras partidas com dicas das cartas, da 3ª em diante só das classes. **Plano futuro anotado**: Lenda com chefes **multiclasse** (2 classes × 1 do jogador) depois de zerar o Casual e fechar o balanceamento — não implementar antes.

- **Chefões finais — Demônio × Anjo (2027-01-02, teste relatado e
  configuração aprovada por Vitor)**: pedido era o Anjo só um pouco mais
  forte que o Demônio ("luz vencendo trevas", ~10% a mais). Configuração
  original (Bênção curando PV e Escudo de Luz 🎲5-6 sem cooldown) deu
  Anjo ~**87%** — forte demais. Ajuste aprovado: Demônio inalterado
  (Pacto 🎲5-6 +3 ⚔, Chama 🎲6, Alma 🎲4-6), Bênção **só em minion**
  (não cura PV) e Escudo **só no 🎲6 com cooldown 2** → **Anjo 55,4% ×
  Demônio** em 2.000 partidas simuladas. Com deck Veterano +1 contra as
  classes normais: Demônio ~**66%** e Anjo ~**69%** (chefão de verdade,
  Anjo um pouco acima). Números do relato do teste de 2027-01-02;
  conferir em playtest real antes de qualquer novo ajuste.
- **Ritmo dos chefões + jogador multiclasse (2027-01-02, playtest do
  Vitor)**: no teste real o Demônio ativava habilidade quase todo turno
  (3 dados) e o deck limitado do jogador não recuperava. Ajuste: chefão
  tenta **1 habilidade/turno** (escolhe a melhor por chance × impacto,
  rola 1 dado, **não repete** a do turno anterior) e **2/turno com ♥2
  ou menos**. Em compensação, no **Veterano** (fases 7-8) o jogador leva
  **2 classes** contra o chefão. **Sem simulação nova** — os % acima são
  do ritmo antigo (3 dados, jogador 1 classe); conferir no playtest se
  o conjunto não pendeu demais pro jogador.

- **Decks mistos multiclasse (2027-01-02, pedido do Vitor)**: 30 decks
  ordenados (6×5), todos 31 cartas. Construção: mistura ponderada das
  receitas das duas classes (primeira ⅔, segunda ⅓, quantidades e
  valores arredondados) + assinatura da segunda classe deslocando
  1 ponto (sobe o traço dela, tira de outro lugar) — sem inflar o
  total; soma numérica entre 88 (Engenheiro+Médico) e 104
  (Berserker+Espadachim / Recrutador+Berserker), na faixa dos decks de
  classe (88–102). **Sem simulação ainda** — conferir no playtest
  contra os chefões do Veterano (deck +1) se o misto acompanha sem
  passar do ponto; receitas em `DECKS.md`.
