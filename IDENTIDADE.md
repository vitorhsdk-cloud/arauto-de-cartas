# Identidade do Arauto de Cartas

Documento vivo do padrão do jogo, decidido por Vitor. Toda atualização de design, som, texto ou animação deve seguir este documento — e quando Vitor pedir algo novo de game design, atualizar este documento junto, pra o padrão ir aprimorando.
Consultar junto com o `GUIA-DO-CODIGO.md` (mapa dos setores do código).

## Design e tela
- Pouca informação fixa na tela; detalhe só ao tocar (ex.: explicação atrás de (?)).
- **Uma coisa por tela**, sem informação empilhada embaixo da outra: abertura só entrar (logo, Jogar como convidado, usuário/senha, Entrar/Criar conta); multiplayer só criar sala ou entrar com código.
- **Explicação sempre atrás de (?)**: a tela mostra só o botão/campo; o porquê (convidado × conta, modo, classe) abre no (?) — nunca parede de texto na tela principal.
- **Ranking global em tela própria**, acessada pelo botão 🏆 Ranking — nunca embutido no lobby, na sala ou na escolha de classe. No Perfil fica só o resumo do próprio jogador + o botão.
- **Seletores em cascata**: tocar no botão e as opções descem (Modo de jogo da Campanha, classe na sala online) — lista fechada por padrão, sem ocupar a tela toda.
- Cartas grandes, linhas resumidas; nada de parede de texto na mesa.
- **Cabeçalho de cada lado numa linha só, centralizado** (decidido por Vitor em 2026-12-31): avatar, nome, classe, vida (dado no tamanho de sempre) e os contadores 🂠/✋/⚔/🛡/⚰ logo ao lado da vida, um do ladinho do outro — contador nunca cai pra linha separada embaixo do nome; quem encolhe é o nome (reticências). Embaixo, **controles também numa linha só**: selo da fase (Preparação/Ataque) à esquerda e Atacar/Encerrar turno dividindo o resto da largura, alinhados, sem quebra.
- **Nada de selo de texto sobre as cartas** (decidido por Vitor em 2026-12-31): sem "prontidão · ⛺4", "sem arma", "já atacou", "+1 passiva", "Volta amarelo", "5 turnos" sobrepostos quebrando linha. Custo/espaço de acampamento aparece **só no resumo** (caixa ⛺ usado/total + livre, e os contadores 🂠/✋/⚔/🛡/⚰ ao lado da vida, na mesma linha do nome — só ícone + número). Estado se mostra no visual: prontidão brilha, stand by tracejado e apagado (⏳), já atacou cinza (✓), sem arma = vaga da arma vazia tracejada; marca na carta só ícone (+número quando conta: 🩺 turnos, 🪓+fúria, ⚔×2, 📯, 🔧). Armadilha do dono = símbolo + cor (⇄/⊘), passiva = +valor e turnos só no dado, Repelir só 🛡 (+♥ pro dono). Na carta ficam os números essenciais ⚔/♥.
- Modos e classes em lista vertical quando a lista abre, nunca cards quadrados lado a lado.
- Partida fullscreen limpa: só a mesa e o menu ☰.
- Ícone ao lado do nome da classe; dado 3D só na vida do jogador, duração da passiva, abertura e classe — nunca em minions/Repelir.
- Aura de raridade pelo valor atual com buff: 7 dourado, 8 azul diamante, 9+ roxo pulsando. Repelir virado não brilha.
- Termos do jogo: vermelho = guerreiro, amarelo = arma, verde = acampamento, efeito = habilidade. Nunca "monstro", "magia/feitiço" nem "elixir" na tela do jogador.

## Texto e diálogos
- Respostas e textos curtos e diretos.
- **Ação não se descreve, se anima** (decidido por Vitor em 2026-12-31): nada de banner/toast contando cada ação ("IA atacou X", "usou Repelir", "convocou…") — o texto some rápido demais pra ler e só polui a tela. No lugar: seta de ataque, carta grande no centro, ícone do evento, número de dano, pop/flash na carta que mexeu.
- Texto na mesa só onde dá tempo de ler e é necessário: balão de diálogo do chefe, decisão do jogador (banner de escolha), fim de partida, menus e status/espera do multiplayer (aguardando defesa, desconectou). O detalhe do que aconteceu fica no registro da partida.
- Na campanha principal (Veterano/Lenda), cada chefe tem nome, personalidade e diálogos só dele — o jogador não fala.
- **Nomes na mesa e no registro (2027-01-02):** o cabeçalho mostra o **nome do chefe da fase/classe** (ex.: Sira) em vez de "IA média" — em qualquer dificuldade da Campanha e no solo com classe — e o **nome de usuário** do jogador em vez de "Você" (convidado segue "Você"). O registro da partida usa os mesmos nomes. Os diálogos do chefe continuam só no Veterano/Lenda.
- **Tutorial do Aprendiz:** dica discreta no topo da mesa, uma de cada vez, com botão "Entendi" e sumindo sozinha — nunca bloqueia toque nem trava a partida. 2 primeiras partidas: cartas; depois, só classes.
- Falas em balões discretos durante a luta, sem travar a partida e sem repetir toda hora.
- Registro da partida cronológico e copiável no fim.
- **Sininho de atualizações (2027-01-02):** botão 🔔 no canto superior direito do menu (abertura e menu principal), com pontinho vermelho quando há versão que o jogador ainda não viu. Ao tocar, abre o log: data + mudanças em linguagem simples, mais recente primeiro, e o pontinho apaga (última versão vista guardada na conta/perfil e no aparelho). Toda atualização futura entra no log e sobe a versão — ver `ATUALIZACOES.md`.

## Som
- Efeitos temáticos só em quatro classes: Médico sino de cura; Arqueiro swoosh grave bem rápido (~0,18s) + "pah" no fim (aprovado por Vitor em 2026-12-31); Recrutador corneta; Engenheiro martelo de forja e estalo na perfuração. **Espadachim e Berserker não têm efeito temático** (decidido por Vitor em 2026-12-31, após testar "xwim", correntes e rugido e não aprovar): os dois golpes do Espadachim e o ataque/contra-ataque do Berserker usam o som de ataque padrão, e a fúria não ruge — não recolocar.
- Balão de fala do chefe abre com beep profundo e grave.
- Trilha por fase da campanha; no Veterano/Lenda, versão mais intensa por luta.
- Efeitos acima da trilha; som e trilha ligáveis/desligáveis no menu ☰ sem sair da partida.
- Fadiga: corte abrupto da trilha, um grave profundo único.

## Animação
- Todo evento importante tem destaque visual temporário **sem texto**: armadilha/Volta e Repelir revelando só a carta grande no centro (~1,3s, sem título nem descrição embaixo — a seta do slot mostra de quem é), bola sacrificada idem; passiva expirando, fadiga, habilidade de classe, lendário imune e campo voltando pra mão mostram só o ícone grande do evento pulsando.
- Ataque é seta + destaque de quem ataca/alvo + número de dano flutuante (ícone + número, sem palavra). Convocação, acampamento, +2 e Repelir virado: pop na carta que entrou. IA armando armadilha: flash no slot. Dado de classe da IA: ícone + número do dado.
- Animações em fila curta, sem travar a partida além do necessário.
- O jogador nunca deve ficar perdido sobre o que acabou de acontecer — mas quem conta é a animação e a mesa, não uma frase saltitando.
- Perigo dessatura a mesa de forma **fixa, sem pulsar**: o pulso de saturação em ritmo de coração (fadiga/2 PV) foi **removido a pedido do Vitor em 2026-12-31** ("pode desabilitar aquele pulsar da fadiga, pode tirar") — deck zerado não mexe mais na cor da mesa (a trilha da fadiga segue). O que fica: 2 PV = cores bem apagadas (saturação ~50%), fixas; 1 PV = mesa quase cinza (saturação ~18%, um pouco mais escura), fixa. Transição lenta (~3s) pra nunca parecer corte seco, só na partida (menu e overlays normais) e sem atrapalhar a leitura das cartas. Não recolocar o pulso. **Reafirmado por Vitor em 2027-01-01** ("o jogo tá pulsando cinza ao entrar em fadiga. Não quero isso, escala de cinza somente se a vida tiver baixa"): fadiga/deck zerado não mexe na cor da mesa de jeito nenhum — cinza é só 2 PV (apagado) e 1 PV (quase cinza), fixos.

## Regras de ouro do design
- Uma decisão por vez com Vitor; correções dele valem exatamente, sem recolocar o que ele removeu.
- Separar regra decidida por Vitor de suposição do assistente.
- Balanceamento se prova em simulação classe vs classe e em partida real dele.


## Chefões finais — cenário, música e efeitos (2027-01-02)

- Demônio: mesa **preta carvão**, relâmpagos ocasionais no fundo e
  partículas de chama neon vermelho **bem sutis, só nas bordas** — nunca
  no meio da tela, nunca atrapalhando a leitura. Trilha **eletrônica
  épica de ~3 min**.
- Anjo: cenário **branco limpo celestial** (refeito 2027-01-02: fundo
  amarelado removido), dourado **discreto** em filete e partículas de
  luz sutis nas bordas. Trilha **épica com trompetes de ~3 min**.
  Epíteto **o Guardião do Limiar** e fase **O limiar de luz**: título e
  textos pré-luta **não entregam o desfecho**.
- Cada habilidade nova (Pacto, Chama, Alma, Bênção, Julgamento, Escudo)
  tem **animação visual própria e som próprio**, no padrão da casa:
  ação se anima (ícone/número na carta), detalhe textual fica no
  registro. São exceção nova pedida pelo Vitor — **não** recolocar
  efeitos temáticos removidos de Espadachim/Berserker.
- Diálogos de família: Demônio desiste reclamando sem xingamento pesado;
  Anjo não morre — em ♥1 reconhece o esforço e aceita a derrota.
