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
- **Bloqueio verde contra lendário (2027-01-01, decisão de Vitor)**: lendário cedo (ex.: fundido ⚔10 no turno 3) não tinha counter — Repelir máx. ♥6 e armadilha imune. Agora o verde ativa contra lendário porque mira o acampamento: anula o ataque, bane o maior acampamento não-lendário e, se não couber, o dono escolhe quem volta pra mão (inclusive o lendário/fundido). Amarelo/vermelho/Volta seguem sem ativar. Sem rodada nova de simulação ainda — conferir efeito em Engenheiro (fundido lendário) e Arqueiro na próxima.
- **Berserker, deck variante B (2027-01-01, aprovado por Vitor)**: teste de 1.000 partidas, IA casual — Berserker 44,8% geral (13,3 turnos em média; 🔧 61% · ⚔️ 51% · 🩺 42% · 📯 39% · 🏹 23%, o pior confronto). Variante com mais arma e menos guerreiro/acampamento **piorou pra 35%** — o problema não é arma fraca, é Arqueiro/Recrutador não deixarem ele apanhar e sobreviver pra gerar fúria; não repetir. Três variantes, 1.000 partidas cada (atual refeito nas mesmas seeds: 43%): A (+guerreiro ♥6, −arma) 44,9% · **B (+acampamento ⛺7, −arma ⚔3) 45,4%** · C (os dois) 45,1%. B foi a única a melhorar contra Arqueiro (21%→25%) e Médico (39%→49%) sem perder do Engenheiro. Ganho pequeno, dentro da margem — gargalo segue o matchup com Arqueiro. Aplicada a B: ⛺6,7,7,8,6,7 · ♥6,6,5,6,5,6,4 · ⚔4,3,4,3,4,5 (31 cartas).
- **Nerf do Arqueiro (2027-01-01, decisão de Vitor)**: era a classe mais forte (~70%) ativando no dado 5–6 com cooldown 2. Agora ativa **só no 6**, cooldown 2 mantido — chance por tentativa cai de 2/6 pra 1/6. Sem rodada nova de simulação ainda — conferir se cai pra faixa dos 50% sem despencar, e o efeito no matchup Berserker × Arqueiro junto com o deck B.
