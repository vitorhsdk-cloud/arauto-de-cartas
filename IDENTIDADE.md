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
- Modos e classes em lista vertical quando a lista abre, nunca cards quadrados lado a lado.
- Partida fullscreen limpa: só a mesa e o menu ☰.
- Ícone ao lado do nome da classe; dado 3D só na vida do jogador, duração da passiva, abertura e classe — nunca em minions/Repelir.
- Aura de raridade pelo valor atual com buff: 7 dourado, 8 azul diamante, 9+ roxo pulsando. Repelir virado não brilha.
- Termos do jogo: vermelho = guerreiro, amarelo = arma, verde = acampamento, efeito = habilidade. Nunca "monstro", "magia/feitiço" nem "elixir" na tela do jogador.

## Texto e diálogos
- Respostas e textos curtos e diretos.
- Na campanha principal (Veterano/Lenda), cada chefe tem nome, personalidade e diálogos só dele — o jogador não fala.
- Falas em balões discretos durante a luta, sem travar a partida e sem repetir toda hora.
- Registro da partida cronológico e copiável no fim.

## Som
- Efeitos temáticos por classe: Espadachim "xwim" na ativação e em cada golpe do ataque duplo; Berserker correntes atacando e rugido na fúria; Médico sino de cura; Arqueiro zunido de flecha; Recrutador corneta; Engenheiro martelo de forja e estalo na perfuração.
- Balão de fala do chefe abre com beep profundo e grave.
- Trilha por fase da campanha; no Veterano/Lenda, versão mais intensa por luta.
- Efeitos acima da trilha; som e trilha ligáveis/desligáveis no menu ☰ sem sair da partida.
- Fadiga: corte abrupto da trilha, um grave profundo único.

## Animação
- Todo evento importante tem destaque visual temporário e legível: armadilha/Volta revelando a carta grande no centro (~1,3s, quem ativou + efeito + resultado), Repelir revelando, passiva expirando, bola sacrificada, fadiga, habilidade de classe, lendário imune, campo voltando pra mão.
- Animações em fila curta, sem travar a partida além do necessário.
- O jogador nunca deve ficar perdido sobre o que acabou de acontecer.
- Perigo dessatura a mesa, bem discreto e gradual: deck do jogador zerado (fadiga) ou 2 PV = cores perdem vibração e voltam em ritmo de coração (~2,6s); 1 PV = perda de saturação maior e fixa. Transição lenta (~3s) pra nunca parecer corte seco, só na partida (menu e overlays normais) e sem atrapalhar a leitura das cartas.

## Regras de ouro do design
- Uma decisão por vez com Vitor; correções dele valem exatamente, sem recolocar o que ele removeu.
- Separar regra decidida por Vitor de suposição do assistente.
- Balanceamento se prova em simulação classe vs classe e em partida real dele.
