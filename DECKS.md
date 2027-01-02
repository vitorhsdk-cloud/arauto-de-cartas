# Arauto de Cartas — Decks

Receitas dos decks. O código segue este documento: mudou uma receita aqui, o código é atualizado a partir daqui (setor §11 do `index.html`).
Todos os decks têm 31 cartas: acampamentos ⛺ + guerreiros ♥ + armas ⚔ + 12 habilidades (+2 e Volta em dobro, Bloqueio 1 de cada cor, bola preta ×1).

## Deck padrão
- ⛺ 5,6,6,7,7,7 · ♥ 3,4,4,5,5,6,4 · ⚔ 3,4,4,5,5,6 (6/7/6 + 12 habilidades = 31, espaço máx ⛺21)
- Balanceado pra funcionar com qualquer classe, sem especialidade e sem ponto fraco: 6 acampamentos dão fôlego pro Recrutador drenar e pro Médico/Engenheiro caberem o campo; guerreiros ♥4–6 sobrevivem pra virar fúria do Berserker e parede de Repelir do Arqueiro; 6 armas ⚔3–6 ainda dão o segundo golpe do Espadachim. Nenhum deck de classe é dominado por ele. Deck do inimigo no Aprendiz e preset Equilibrado do solo.

## Decks das classes
- ⚔️ **Espadachim** — armas altas pro segundo golpe matar.
  ⛺ 6,7,7,7,6 · ♥ 3,3,4,4,5,5,4 · ⚔ 5,6,6,5,6,5,6
- 🩺 **Médico** — pares médios que cabem no acampamento, convocar cedo e seguido.
  ⛺ 7,7,8,7,6 · ♥ 4,5,4,5,3,4,5 · ⚔ 5,4,5,4,3,5,4
- 🔧 **Engenheiro** — corpos pra fundir sem cair antes.
  ⛺ 5,6,6,7,7 · ♥ 4,4,4,5,4,3,4 · ⚔ 4,4,4,3,5,4,5
- 🪓 **Berserker** — vida alta pra apanhar e sobreviver, 6 acampamentos pra caber corpo grande (variante B, 2027-01-01: +1 ⛺7, −1 ⚔3).
  ⛺ 6,7,7,8,6,7 · ♥ 6,6,5,6,5,6,4 · ⚔ 4,3,4,3,4,5
- 🏹 **Arqueiro** — controle e Repelir, 8 guerreiros ♥3–5 (variante V1, 2027-01-02: curva baixada de ♥6,5,6,4,5,6,3,5 pra parede quebrar mais fácil sem tocar na flecha; ~63% na simulação com a IA corrigida).
  ⛺ 6,7,7,6,7 · ♥ 5,5,5,4,5,4,3,5 · ⚔ 4,5,4,5,3,6
- 📯 **Recrutador** — 7 acampamentos altos pra drenar sem perder espaço.
  ⛺ 7,7,8,7,8,6,7 · ♥ 3,4,4,5,4,5 · ⚔ 4,4,5,4,3,5

## Decks do Veterano (só o chefe, só no Veterano)
- Mesma receita do deck da classe com **cada carta numérica +1** (teto ⛺8 nos acampamentos, pra não dar lendário de graça), mesmas quantidades e 12 habilidades = 31 cartas. Objetivo (2027-01-02): forçar o jogador a montar deck próprio. Aprendiz (deck padrão), Casual e Lenda (deck da classe) não mudam.
- ⚔️ **Espadachim** ⛺ 7,8,8,8,7 · ♥ 4,4,5,5,6,6,5 · ⚔ 6,7,7,6,7,6,7
- 🩺 **Médico** ⛺ 8,8,8,8,7 · ♥ 5,6,5,6,4,5,6 · ⚔ 6,5,6,5,4,6,5
- 🔧 **Engenheiro** ⛺ 6,7,7,8,8 · ♥ 5,5,5,6,5,4,5 · ⚔ 5,5,5,4,6,5,6
- 🪓 **Berserker** ⛺ 7,8,8,8,7,8 · ♥ 7,7,6,7,6,7,5 · ⚔ 5,4,5,4,5,6
- 🏹 **Arqueiro** ⛺ 7,8,8,7,8 · ♥ 6,6,6,5,6,5,4,6 · ⚔ 5,6,5,6,4,7
- 📯 **Recrutador** ⛺ 8,8,8,8,8,7,8 · ♥ 4,5,5,6,5,6 · ⚔ 5,5,6,5,4,6

## Presets genéricos (solo)
- Leve 28 · Equilibrado 31 · Pesado 36. Construtor personalizado: 20–40 cartas, Volta só amarelo (receita antiga com Volta verde/vermelha é convertida pra amarela ao importar/carregar).


## Decks dos chefões finais (só Veterano/Lenda; classe só do admin)

- 😈 **Demônio** ⛺ 6,7,7,6,7 · ♥ 4,5,4,5,3,4,5 · ⚔ 5,6,5,4,6,5,4 —
  armas altas pro Pacto de Sangue somar +3 e corpos pra sacrificar.
- 👼 **Anjo** ⛺ 7,7,8,7,6 · ♥ 5,5,4,5,4,5,4 · ⚔ 4,5,5,4,6,5,4 —
  acampamentos altos e guerreiros firmes pra Bênção manter o campo.
- Veterano (curva +1, teto ⛺8): Demônio ⛺ 7,8,8,7,8 · ♥ 5,6,5,6,4,5,6 ·
  ⚔ 6,7,6,5,7,6,5. Anjo ⛺ 8,8,8,8,7 · ♥ 6,6,5,6,5,6,5 ·
  ⚔ 5,6,6,5,7,6,5. Lenda: deck normal da classe.

## Deck automático por estilo (🤖, 2027-01-02)
- Entrada em Perfil → Meus decks e nas telas de escolha de deck (Campanha/
  multiplayer): o jogador escolhe **ritmo** (🔥 agressivo = deck menor e
  armas altas pra fechar antes da fadiga; ⚖️ equilibrado = ~31 cartas;
  🛡 defensivo = deck maior, vida/Repelir, vencer no desgaste), **foco**
  (🦣 minions grandes = poucos corpos de valor alto; 👥 muitos corpos =
  campo cheio de valores médios; 🪤 controle = Repelir/armadilha/+2 de
  vida) e **classe** (ajuste fino: Espadachim/Demônio arma +1,
  Berserker/Anjo vida +1, Médico pares ≤5, Recrutador +1 acampamento,
  Engenheiro 6 acampamentos, Arqueiro +1 guerreiro pra parede).
- Receita gerada sempre válida (20–40 cartas, Bloqueio 1 de cada cor,
  bola preta 1), com nome próprio; dá pra gerar outra variação (±1 em
  parte das cartas), ajustar no editor e salvar em Meus decks.
- Com estatísticas na conta (`playerProfile.stats`, ≥3 partidas), o
  criador sugere classe mais usada + ritmo pela duração média
  (≥13 turnos → agressivo) e pelo aproveitamento (<45% → defensivo) e
  foco pela classe — só pré-seleciona, quem decide é o jogador.
  Código: `generateAutoDeck`/`autoDeckSuggestion`/`renderAutoDeck` (§13).
