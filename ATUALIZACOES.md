# Arauto de Cartas — Atualizações

Log de atualizações que o jogador vê no sininho 🔔 do menu (canto superior
direito). Este arquivo é o espelho em texto do `CHANGELOG` que mora no
`index.html` (§19, junto do `renderMenu`) — os dois dizem a mesma coisa.

> **Regra (pedido do Vitor, 2027-01-02): toda atualização do jogo entra
> aqui.** Ao publicar qualquer mudança:
>
> 1. Adicione uma entrada nova **no topo** da lista (mais recente primeiro),
>    com data e mudanças em linguagem simples, do ponto de vista do jogador.
> 2. Suba a versão (`GAME_VERSION` no `index.html`) — é isso que faz o
>    pontinho vermelho aparecer no sininho de quem ainda não viu.
> 3. Espelhe a entrada nos dois lugares: `CHANGELOG` no `index.html` e este
>    arquivo (raiz do projeto **e** `assets/`, iguais).

---

## v2.5 — 2 de janeiro de 2027 · 🔧 Fundido volta fundido pra mão

- O minion fundido do 🔧 Engenheiro não desmonta mais quando volta
  pra mão: se o Bloqueio verde banir o acampamento dele (ou o espaço
  estourar, ou ficar sem acampamento), ele volta como **uma carta
  só**, já com o ⚔ e o ♥ somados — tipo ⚔12/♥11 numa carta metade
  amarela, metade vermelha. Nada de virar 4 cartas na mão e ter que
  descartar um monte.
- Pra baixar ele de novo, é só tocar na carta fundida e convocar
  pagando o **espaço total** dele: entra em stand by, igual a um
  minion novo, e continua fundido — perfuração na vizinha,
  vazamento pro PV sem vizinha e golpe direto tirando 2 pontos.
- Se você descartar a carta fundida, aí sim as cartas que formam
  ela vão pro cemitério. E o Bloqueio amarelo continua desarmando:
  arma banida, fusão desfeita. Vale pra você, pra IA e no
  multiplayer.

## v2.4 — 2 de janeiro de 2027 · 🎖🎖 30 decks mistos multiclasse

- Agora cada combinação de duas classes tem um deck próprio: são
  **30 decks mistos** — 6 escolhas pra primeira classe × 5 pra segunda.
  A **ordem importa**: a primeira é a **base** do deck (⅔ da receita) e
  a segunda é o **tempero** (⅓ + a assinatura dela). Espadachim +
  Médico é um deck; Médico + Espadachim é outro.
- 🔥 No **Veterano**, contra o 😈 Demônio e o 👼 Anjo: escolheu as duas
  classes, a tela de deck abre com o **deck misto** da sua combinação
  no topo — ao lado do deck da primeira classe, do deck padrão, do
  personalizado e do 🤖 automático (que agora soma o ajuste das duas
  classes).
- 🎖🎖 No **Multiclasses do multiplayer** é igual: escolheu as duas
  classes na sala, aparece a escolha do deck (misto, da primeira
  classe, padrão, personalizado ou automático) — a partida só começa
  depois que os dois escolherem classe e deck.
- Quer mexer no misto? No personalizado, criar um deck novo já nasce
  da receita do deck misto da sua combinação, pra ajustar carta por
  carta e salvar em Meus decks.

## v2.3 — 2 de janeiro de 2027 · 😈👼 Chefões com ritmo novo — e você de 2 classes no Veterano

- Demônio e Anjo não rolam mais os 3 dados de uma vez: cada um tem 3
  habilidades, mas usa UMA por turno — ele escolhe a melhor pro momento
  (chance × impacto), rola 1 dado e no turno seguinte não pode repetir a
  anterior. Quando ele estiver com ♥2 ou menos, aí sim tenta duas
  habilidades por turno: o finalzinho aperta.
- 🔥 No Veterano, nas fases 7 (😈 Demônio) e 8 (👼 Anjo), você escolhe
  DUAS classes pra lutar (multiclasse, cada uma com seu dado/cooldown; o
  deck da classe é o da primeira). O resto do Veterano e a 💀 Lenda
  seguem com 1 classe.
- Cenário do Anjo refeito: branco limpo celestial, dourado discreto e
  partículas de luz sutis nas bordas — sem aquele fundo amarelado. Ele
  agora é o Guardião do Limiar, e a fase 8 virou O limiar de luz.
- Cabeçalho da mesa corrigido no celular: nome e título não cortam mais
  e os contadores (deck, mão, campo, Repelir, cemitério) ficam numa
  linha própria, alinhados.

## v2.2 — 2 de janeiro de 2027 · 🤖 Deck automático pelo seu estilo

- Novo 🤖 Deck automático em Perfil → Meus decks (e nas telas de escolha
  de deck da Campanha e do multiplayer): em vez de montar carta por carta,
  você escolhe o ritmo (🔥 agressivo, ⚖️ equilibrado ou 🛡 defensivo), o
  foco (🦣 minions grandes, 👥 muitos corpos ou 🪤 controle) e a classe —
  e o jogo gera a receita na hora, com nome, dentro dos limites de sempre
  (20 a 40 cartas, Bloqueio 1 de cada cor, bola preta 1).
- Dá pra gerar outra variação com um toque, ajustar a receita gerada no
  editor carta por carta e salvar em Meus decks pra usar na Campanha e no
  multiplayer, igual a qualquer deck personalizado.
- Quem já jogou partidas na conta recebe uma sugestão pelo próprio jogo:
  a classe mais usada, a duração média das partidas (partida longa pede
  deck direto, pra fechar antes da fadiga) e o aproveitamento já vêm
  pré-selecionados — é só mudar o que quiser.

## v2.1 — 2 de janeiro de 2027 · 😈👼 Chefões finais: Demônio e Anjo

- A Campanha ganhou dois chefões finais, só no 🔥 Veterano e na 💀 Lenda
  (agora são 8 fases nesses modos, em sequência depois da fase 6;
  Aprendiz/Casual seguem com 6): fase 7 😈 Demônio, o Senhor do Pacto, e
  fase 8 👼 Anjo, o Guardião do Limiar. Os dois falam durante a luta, com
  diálogos próprios.
- Cada chefão é uma classe com 3 habilidades e 3 dados por turno (um dado
  por habilidade), com animação e som próprios. Demônio: 🩸 Pacto de
  Sangue (🎲5-6, sacrifica um minion e outro ganha +3 ⚔), 🔥 Chama do
  Inferno (🎲6, 1 de dano em todos os seus minions) e 👻 Alma Roubada
  (🎲4-6, sua última tropa caída volta do lado dele com ♥1). Anjo:
  ✨ Bênção (🎲4-6, cura 2 ♥ de um minion — não cura PV), ⚖️ Julgamento
  (🎲6, bane a arma do seu minion mais forte) e 🛡️ Escudo de Luz (🎲6,
  cooldown 2, Repelir ♥5 grátis virado).
- Cenários e músicas próprios: contra o Demônio a mesa fica preta carvão,
  com relâmpagos e brasas neon vermelhas sutis nas bordas, e a trilha é
  eletrônica e épica, com cerca de 3 minutos. Contra o Anjo o cenário é
  branco celestial com detalhes dourados e partículas de luz, e a trilha
  é épica com trompetes, também com cerca de 3 minutos.
- Os dois têm diálogos próprios até o fim da luta — e o Demônio
  desiste reclamando (sem xingamento pesado: jogo de família).
- Vencer os chefões rende título e emblema novos: 😈 Matador de Demônios
  e 👼 Lutou com Anjo (como Jacó, que lutou com o anjo) — aparecem no
  Perfil, no ranking e no perfil do jogador. As classes Demônio e Anjo
  são exclusivas dos chefões: não são jogáveis.

## v2.0 — 2 de janeiro de 2027 · 🧪 Perfil no ranking e Beta Tester

- Novo emblema exclusivo 🧪 Beta Tester pra quem testou o jogo no começo
  (Vitor e Mateus): selo ao lado do nome no ranking, no perfil e no menu,
  selecionável no Perfil igual ao Fundador 2026.
- No 🏆 Ranking, tocar num nome abre o perfil do jogador: posição, patente,
  pontos, estatísticas de gameplay (partidas, vitórias, aproveitamento,
  campanha por dificuldade, classes desbloqueadas e mais usadas, histórico
  recente) e todos os emblemas dele.
- O cartão do perfil no menu foi reorganizado: avatar, nome, selos e título
  numa leitura limpa, com o atalho Perfil à direita.
- 🔥 Veterano e 💀 Lenda agora são campanha contínua em sequência, igual ao
  Casual: a próxima luta só abre vencendo a anterior naquela dificuldade
  (progresso separado por dificuldade) — e, em compensação, todas as classes
  ficam liberadas pra escolher antes de cada luta, pra todo mundo que zerou
  o Casual.
- Painel administrativo interno pra equipe organizar emblemas, títulos e
  pontos dos jogadores.

## v1.9 — 2 de janeiro de 2027 · 🛡🏹 Repelir: +2 depois de revelado e flecha que revela

- Repelir já revelado agora aceita +2 vermelho direto: +2 ♥ permanente, no
  máximo 1 por corpo, sem ocupar espaço extra.
- A flecha do Arqueiro — a normal e a garantida — pode mirar o Repelir
  virado: ela revela a carta e tira 1 ♥, sem repelir nada. É a estratégia
  pra ver o valor antes de atacar; revelado pela flecha, ele não repele mais.
- Vale pra você, pra IA e no multiplayer.

## v1.8 — 2 de janeiro de 2027 · 🃏 Mulligan e status da mão

- A mão inicial agora é sorteio puro, sem combo montado — e o botão
  Mulligan troca a mão inteira antes da primeira carta: até 3 vezes no
  Aprendiz e no Casual, 1 vez no Veterano, na Lenda e no multiplayer.
- No Aprendiz e no Casual, o status da mão aparece no meio da tela ao
  abrir o turno 1 e a cada mulligan: Impossível, Fraca, Boa ou
  Excelente — pra saber se vale trocar.
- A IA também faz mulligan 1 vez se a mão dela não convoca minion.

## v1.7 — 2 de janeiro de 2027 · 🔔 Sininho de atualizações

- Novo botão 🔔 no canto superior direito do menu: toque pra ver tudo que
  mudou no jogo, da atualização mais recente pra mais antiga.
- Quando sair uma versão nova que você ainda não viu, o sininho ganha um
  pontinho vermelho.

## v1.6 — 2 de janeiro de 2027 · 🪓 Berserker mais forte

- Fúria ao atacar: se o guerreiro do Berserker bate e o alvo sobrevive, ele
  ganha +1 ⚔.
- Contra-ataque igual ao dano: quem bate num guerreiro armado do Berserker e
  não mata leva de volta o mesmo dano que causou (antes era só 1).

## v1.5 — 2 de janeiro de 2027 · 🎓 Tutorial, Veterano mais duro e nomes na mesa

- Aprendiz com tutorial dentro da partida: nas 2 primeiras partidas, dicas
  de como cada carta funciona; da 3ª em diante, só dicas das classes.
- Veterano: os chefes agora usam decks com cartas +1 em tudo — pra vencer,
  vale montar seu próprio deck em vez de usar o padrão.
- Na partida aparece o nome do chefe (ex.: Sira, a Flecha Certeira) e o seu
  nome de usuário, no lugar de "IA média" e "Você".

## v1.4 — 2 de janeiro de 2027 · 🏹 Deck do Arqueiro ajustado

- Os três guerreiros mais altos do Arqueiro baixaram (♥6 viraram ♥5, ♥5 e
  ♥4): a parede dela ficou mais fácil de quebrar, sem mexer na flecha.

## v1.3 — 2 de janeiro de 2027 · 🧠 IA média corrigida

- A IA média só baixava guerreiro sem arma (barreira de vida), nunca armava
  ninguém e ainda descartava as armas. Corrigido pra todas as classes: agora
  ela arma, ataca e pressiona — a Campanha Casual ficou mais difícil de
  verdade.

## v1.2 — 1º de janeiro de 2027 · 🏹 Flecha do Arqueiro reajustada

- A flecha direta agora só ativa tirando 6 no dado, com espera de 3 turnos
  entre um tiro e outro.
- Errou o dado 3 vezes seguidas? A próxima flecha é garantida — mas só
  acerta tropa, nunca direto nos seus pontos de vida.

## v1.1 — 1º de janeiro de 2027 · 🟢 Bloqueio verde pega lendário

- Minion lendário (⚔9+ ou ♥9+) continua imune a Bloqueio amarelo/vermelho e
  Volta, mas o Bloqueio verde agora ativa contra ele: ele mira o
  acampamento, e se o campo não sustentar o espaço, o dono escolhe quem
  volta pra mão — inclusive o lendário.

## v1.0 — 31 de dezembro de 2026 · 🃏✦ Emblema Fundador 2026

- Quem criou conta até 31/12/2026 ganhou o emblema exclusivo Fundador 2026,
  pra sempre: selo dourado ao lado do nome no ranking e na partida,
  selecionável no Perfil.
