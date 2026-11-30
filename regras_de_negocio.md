### RN01: Formação dos jogadores
- A partida tem **exatamente 4 jogadores**, que se enfrentam em duplas.
- Cada jogador é identificado por um **nome**, que não pode ficar vazio, e os nomes devem ser diferentes.
- Os jogadores se sentam em lados opostos da mesa e jogam de forma alternada, seguindo a seguinte formação: 
 
            Jogador Time 1
                          
Jogador Time 2          Jogador Time 2

            Jogador Time 1

### RN02: Baralho
- O baralho tem **40 cartas**: as cartas 8, 9, 10 e os curingas são retirados do baralho comum.
- Hierarquia das cartas **comuns**, da mais fraca para a mais forte:
  `4 < 5 < 6 < 7 < Q < J < K < A < 2 < 3`
- Hierarquia dos **naipes**, da mais fraca para a mais forte:
  `Ouros < Espadas < Copas < Paus`
- No Truco Paulista, **o naipe só conta para as manilhas** (RN12). Duas cartas comuns de mesmo valor (por exemplo, K♣ contra K♦) **empatam** (RN13).

### RN03: Distribuição das cartas
- O baralho é **embaralhado aleatoriamente** antes de cada rodada.
- Cada jogador recebe **3 cartas**, distribuídas de forma alternada.
- Depois da distribuição, a carta seguinte do monte é virada para cima: é a **vira** (RN12).
- Um jogador **nunca pode ver** as cartas do adversário.
- As cartas que sobram no monte não são usadas na rodada.

### RN04: Início da rodada e ordem de jogada
- No começo da partida, o sistema **sorteia** o primeiro distribuidor.
- A cada nova rodada, a função de distribuidor **passa para o outro jogador**.
- Quem abre a **primeira mão** é o jogador que **não distribuiu** (o "mão").
- Nas mãos seguintes, quem abre é o **vencedor da mão anterior**. Se a mão anterior empatou, abre quem também tinha aberto a mão empatada.

### RN05: Disputa das mãos
- Cada rodada tem **até 3 mãos**.
- Em cada mão, cada jogador baixa **uma carta**.
- Vence a mão a carta de **maior força** (RN12).
- Vence a rodada quem ganhar **2 mãos** ou quem levar vantagem pelas regras de desempate (RN13).
- A rodada pode acabar antes da 3ª mão quando o vencedor já estiver definido.

### RN06: Pedido de truco
- O jogador da vez pode pedir truco **antes de baixar sua carta**, em qualquer mão.
- Com o pedido, o jogo fica **pausado** até o adversário responder:
  - **Aceitar**: a rodada passa a valer o nível pedido e o jogo continua de onde parou.
  - **Recusar (correr)**: a rodada termina e quem pediu ganha os pontos da RN07.
  - **Aumentar**: o adversário pede o próximo nível, e quem pediu primeiro passa a ter que responder.
- A sequência de níveis é **Truco (3), Seis (6), Nove (9), Doze (12)**.
- O time do jogador que fez o último pedido aceito **não pode pedir o próximo nível**. Só o time adversário pode aumentar, e só na vez dele ou ao responder a um pedido.
- Não se pode pedir aumento quando a rodada já vale **12**.
- Truco é **proibido** na mão de onze e na mão de ferro (RN14 e RN15).

### RN07: Pontuação
| Situação | Pontos |
|----------|--------|
| Rodada sem truco | 1 |
| Truco aceito | 3 |
| Seis aceito | 6 |
| Nove aceito | 9 |
| Doze aceito | 12 |
| Truco recusado | 1 para quem pediu |
| Seis recusado | 3 para quem pediu |
| Nove recusado | 6 para quem pediu |
| Doze recusado | 9 para quem pediu |
| Mão de onze jogada | 3 |
| Mão de onze recusada | 1 para o adversário |
| Mão de ferro | 1 |

- O placar é atualizado **ao fim de cada rodada**.
- Só o vencedor da rodada recebe pontos.

### RN08: Encerramento da rodada
- A rodada termina quando: (a) o time já tem o resultado garantido nas mãos; (b) alguém recusa um pedido de truco; (c) o time com 11 pontos corre da mão de onze; ou (d) as 3 mãos empatam.
- O sistema soma os pontos ao vencedor e, se ninguém tiver chegado a 12, começa uma nova rodada (RN04).

### RN09: Encerramento da partida
- A partida termina quando um time chega a **12 pontos**. A pontuação final fica limitada a 12, mesmo que a soma passe disso.
- Esse time é declarado **vencedor**.
- O resultado final (placar, vencedor e número de rodadas) é mostrado aos dois times.

### RN10: Validação das jogadas
- Um jogador não pode jogar mais de uma carta na mesma mão.
- Um jogador só pode jogar cartas que estejam na sua mão.
- Um jogador não pode jogar fora da sua vez.
- Uma carta já jogada não volta a ser usada na mesma rodada.
- Com um pedido de truco esperando resposta, ninguém pode jogar carta.
- A carta encoberta só pode ser jogada a partir da 2ª mão (RN16).

### RN11: Reinício do jogo
- Ao fim da partida, o sistema oferece a opção de **começar uma nova partida**.
- Na nova partida, o placar volta a **0 x 0**, o primeiro distribuidor é sorteado de novo e o baralho é **reembaralhado**.
- Os jogadores podem manter os nomes ou informar novos.

### RN12: Vira e manilha
- A **manilha** é o valor que vem **logo depois da vira** na hierarquia, em ciclo: depois do `3` volta o `4`.

  | Vira | 4 | 5 | 6 | 7 | Q | J | K | A | 2 | 3 |
  |------|---|---|---|---|---|---|---|---|---|---|
  | **Manilha** | 5 | 6 | 7 | Q | J | K | A | 2 | 3 | 4 |

- As quatro cartas com o valor da manilha são **mais fortes que qualquer carta comum**.
- Entre manilhas, quem decide é o naipe: **Paus (Zap) > Copas > Espadas > Ouros (Pica-fumo)**. Por isso, duas manilhas nunca empatam.
- **Força numérica** usada pelo sistema:
  - Carta encoberta = **0**
  - Carta comum = posição na hierarquia (4 = **1** … 3 = **10**)
  - Manilha = **10 + ordem do naipe** (Ouros = **11**, Espadas = **12**, Copas = **13**, Paus = **14**)

### RN13: Desempate das mãos
| Resultado das mãos | Vencedor da rodada |
|--------------------|--------------------|
| Um jogador vence a 1ª e a 2ª | Esse jogador (a 3ª mão não é jogada) |
| Cada um vence uma das duas primeiras | Quem vencer a 3ª |
| 1ª vencida por A, 2ª empatada | **A** (quem venceu a 1ª) |
| 1ª empatada, 2ª vencida por B | **B** |
| 1ª e 2ª empatadas | Quem vencer a 3ª |
| 1ª vencida por A, 2ª por B, 3ª empatada | **A** (quem venceu a 1ª) |
| As três empatadas | **Ninguém pontua**, e uma nova rodada começa |

### RN14: Mão de onze
- Vale quando **só um** dos times tem **11 pontos**.
- Antes de qualquer jogada, os jogadores vêem as próprias cartas, e as cartas do seu parceiro e decidem:
  - **Jogar**: a rodada vale **3 pontos**.
  - **Correr**: o adversário ganha **1 ponto** e a rodada termina.
- Na mão de onze **não se pode pedir truco**.

### RN15: Mão de ferro
- Vale quando **os dois** times têm **11 pontos**.
- As cartas são distribuídas **viradas para baixo**, e nenhum jogador vê as próprias cartas. Cada jogador escolhe uma posição (1ª, 2ª ou 3ª carta), e a carta só é revelada quando chega à mesa.
- A rodada vale **1 ponto**, e quem vencer ganha a partida.
- **Não se pode pedir truco** nem jogar carta encoberta.
- Se as três mãos empatarem, uma nova mão de ferro é disputada.

### RN16: Carta encoberta
- A partir da **2ª mão**, o jogador da vez pode jogar uma carta **virada para baixo**.
- A carta encoberta tem força **0**: perde para qualquer carta aberta e empata com outra encoberta.
- O valor da carta encoberta não é revelado ao adversário.

### RN17: Integridade e sigilo
- Só o sistema conhece a ordem do baralho.
- As cartas na mão de cada jogador só aparecem para o próprio dono, na vez dele.
- As cartas abertas na mesa, a vira, a manilha, o valor da rodada e o placar ficam visíveis para os jogadores.
