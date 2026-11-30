# Atores

| Ator | Tipo | Descrição |
|------|------|-----------|
| **Jogador** | Primário (humano) | Participa da partida. Em cada momento ele pode estar em um de dois papéis: **jogador da vez**, que joga carta ou pede truco, e **adversário**, que responde ao truco. |
| **Sistema (Juiz)** | Interno | Embaralha, distribui, valida, apura e pontua. Aparece nos casos de uso incluídos (UC10 a UC12), que não são acionados diretamente pelo jogador. |

## Lista de casos de uso

| ID | Caso de uso | Ator | Relações |
|----|-------------|------|----------|
| UC01 | Iniciar Partida | Jogador | «include» UC10 |
| UC02 | Jogar Carta | Jogador | «include» UC11 e UC12 |
| UC03 | Jogar Carta Encoberta | Jogador | «extend» UC02 |
| UC04 | Pedir Truco | Jogador | — |
| UC05 | Responder Truco | Jogador (adversário) | «include» UC12 (quando recusa) |
| UC06 | Aumentar Aposta | Jogador (adversário) | «extend» UC05 |
| UC07 | Decidir Mão de Onze | Jogador com 11 pontos | «include» UC12 (quando corre) |
| UC08 | Consultar Placar e Mesa | Jogador | — |
| UC09 | Reiniciar Partida | Jogador | «include» UC01 |
| UC10 | Distribuir Cartas | Sistema | incluído |
| UC11 | Apurar Mão | Sistema | incluído |
| UC12 | Encerrar Rodada e Pontuar | Sistema | incluído |

## Especificações

### UC01: Iniciar Partida
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador |
| **Objetivo** | Configurar e começar uma nova partida de Truco Paulista. |
| **Pré-condições** | Nenhuma partida em andamento. |
| **Pós-condições** | Partida criada com placar 0 x 0, primeiro distribuidor sorteado e primeira rodada distribuída. |
| **RN / RF** | RN01, RN02, RN03, RN04 / RF01–RF07 |

**Fluxo principal**
1. O jogador escolhe "Nova partida".
2. O sistema pede o nome dos dois jogadores.
3. O jogador informa os nomes e confirma.
4. O sistema valida os nomes (A1).
5. O sistema cria a partida com placar 0 x 0.
6. O sistema sorteia o primeiro distribuidor.
7. O sistema executa **UC10: Distribuir Cartas**.
8. O sistema mostra a tela de passagem de vez para o jogador "mão" e o caso de uso termina.

**Fluxos alternativos**
- **A1. Nome inválido:** se um nome estiver vazio ou os dois forem iguais, o sistema mostra uma mensagem e volta ao passo 2.
- **A2. Cancelar:** se o jogador cancelar no passo 3, o sistema volta ao menu principal.

---

### UC02: Jogar Carta
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador da vez |
| **Objetivo** | Baixar uma carta na mesa na mão atual. |
| **Pré-condições** | Rodada em andamento, sem pedido de truco esperando resposta, e é a vez do jogador. |
| **Pós-condições** | A carta sai da mão do jogador e vai para a mesa. A vez passa para o outro, ou a mão e/ou a rodada são apuradas. |
| **RN / RF** | RN05, RN10, RN12, RN13 / RF09–RF14 |

**Fluxo principal**
1. O sistema mostra as cartas do jogador da vez, a vira, a manilha e as cartas já na mesa.
2. O jogador escolhe uma carta.
3. O sistema valida a jogada (E1).
4. O sistema tira a carta da mão do jogador e coloca na mesa.
5. Se o adversário ainda não jogou nesta mão, o sistema passa a vez e mostra a tela de passagem de vez (A1).
6. Se os dois já jogaram, o sistema executa **UC11: Apurar Mão**.
7. O sistema verifica se a rodada já tem vencedor (RN13). Se tiver, executa **UC12: Encerrar Rodada e Pontuar** (A2).
8. O sistema começa a próxima mão, dando a vez ao vencedor da mão anterior ou, em caso de empate, a quem abriu a mão empatada.

**Fluxos alternativos**
- **A1. Primeira carta da mão:** o sistema só passa a vez, sem apurar nada.
- **A2. Rodada ainda indefinida:** o fluxo segue para o passo 8.
- **A3. Jogar encoberta:** no passo 2, o jogador pode escolher jogar a carta virada para baixo, o que dispara **UC03**.
- **A4. Mão de ferro:** no passo 1, as cartas aparecem viradas para baixo e o jogador escolhe uma posição (1ª, 2ª ou 3ª). A carta só é revelada ao chegar à mesa.

**Fluxos de exceção**
- **E1. Jogada inválida** (fora da vez, carta que não é do jogador ou truco esperando resposta): o sistema recusa a jogada, mostra o motivo e volta ao passo 2.

---

### UC03: Jogar Carta Encoberta *(estende UC02)*
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador da vez |
| **Pré-condições** | Ser a 2ª ou a 3ª mão e não ser mão de ferro. |
| **Pós-condições** | A carta fica na mesa virada para baixo, com força 0. |
| **RN / RF** | RN16 / RF11 |

**Fluxo principal**
1. O jogador escolhe uma carta e marca "Jogar encoberta".
2. O sistema confirma que a mão atual é a 2ª ou a 3ª (E1).
3. O sistema registra a jogada com força 0 e mostra o verso da carta para o adversário.
4. O fluxo volta ao passo 5 do UC02.

**Fluxos de exceção**
- **E1. Primeira mão ou mão de ferro:** a opção fica desabilitada. Se mesmo assim for acionada, o sistema recusa e mostra a mensagem.

---

### UC04: Pedir Truco
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador da vez |
| **Objetivo** | Aumentar o valor da rodada. |
| **Pré-condições** | Rodada normal (não é mão de onze nem de ferro), é a vez do jogador, ele ainda não jogou nesta mão, não há pedido esperando resposta, o valor atual é menor que 12 e o último pedido aceito não foi dele. |
| **Pós-condições** | Pedido registrado e esperando a resposta do adversário. |
| **RN / RF** | RN06 / RF15, RF17, RF23 |

**Fluxo principal**
1. O jogador escolhe "Truco!". O rótulo do botão muda conforme o nível seguinte: Truco, Seis, Nove ou Doze.
2. O sistema verifica se o pedido é permitido (E1).
3. O sistema registra o pedido do próximo nível e pausa o jogo.
4. O sistema mostra a tela de passagem de vez ao adversário com o pedido de resposta.
5. O fluxo segue para **UC05: Responder Truco**.

**Fluxos de exceção**
- **E1. Pedido não permitido:** o botão fica desabilitado. Se mesmo assim for acionado, o sistema mostra o motivo (por exemplo, "Você não pode aumentar a própria aposta" ou "Truco proibido na mão de onze").

---

### UC05: Responder Truco
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador adversário (quem recebeu o pedido) |
| **Objetivo** | Aceitar, recusar ou aumentar o pedido de aposta. |
| **Pré-condições** | Existe um pedido de truco esperando resposta. |
| **Pós-condições** | Aposta aceita (o valor da rodada muda), aposta aumentada (o pedido volta para quem pediu antes) ou rodada encerrada por recusa. |
| **RN / RF** | RN06, RN07 / RF16–RF18 |

**Fluxo principal (aceitar)**
1. O sistema mostra ao adversário o pedido ("Seu adversário pediu TRUCO, valendo 3") e as cartas dele.
2. O adversário escolhe "Aceitar".
3. O sistema muda o valor da rodada para o nível pedido e registra quem fez o pedido.
4. O sistema devolve a vez a quem estava jogando antes do pedido, que continua no passo 2 do UC02.

**Fluxos alternativos**
- **A1. Recusar (correr):** no passo 2, o adversário escolhe "Correr". O sistema dá a quem pediu o valor vigente antes do pedido (RN07) e executa **UC12**.
- **A2. Aumentar:** no passo 2, o adversário escolhe "Seis", "Nove" ou "Doze", o que dispara **UC06**.

---

### UC06: Aumentar Aposta *(estende UC05)*
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador adversário |
| **Pré-condições** | O nível pedido é menor que Doze. |
| **Pós-condições** | Novo pedido registrado, agora esperando resposta do outro jogador. |
| **RN / RF** | RN06 / RF16, RF17 |

**Fluxo principal**
1. O adversário escolhe aumentar.
2. O sistema registra que o nível anterior foi aceito de forma implícita e que um novo pedido foi feito no nível seguinte.
3. Os papéis se invertem: quem pediu primeiro agora precisa responder.
4. O fluxo volta ao UC05 com os papéis trocados.

**Regra de exceção**
- Se o nível pedido já for **Doze**, a opção de aumentar não aparece.

---

### UC07: Decidir Mão de Onze
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador com 11 pontos |
| **Pré-condições** | Só um jogador tem 11 pontos e as cartas já foram distribuídas. |
| **Pós-condições** | A rodada segue valendo 3 pontos, sem truco, ou termina com 1 ponto para o adversário. |
| **RN / RF** | RN14 / RF21, RF23 |

**Fluxo principal**
1. O sistema mostra ao jogador com 11 pontos as suas cartas e a vira, com a pergunta "Mão de onze: jogar ou correr?".
2. O jogador escolhe "Jogar".
3. O sistema define o valor da rodada como 3 e bloqueia o truco.
4. A rodada começa normalmente (UC02).

**Fluxos alternativos**
- **A1. Correr:** no passo 2, o jogador escolhe "Correr". O sistema dá 1 ponto ao adversário e executa **UC12**.

---

### UC08: Consultar Placar e Mesa
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador |
| **Pré-condições** | Partida em andamento. |
| **Pós-condições** | Nenhuma alteração no estado. |
| **RN / RF** | RN17 / RF20, RF27 |

**Fluxo principal**
1. O jogador abre o painel de informações, que fica sempre visível na tela.
2. O sistema mostra o placar, a vira, a manilha, o valor atual da rodada, o resultado das mãos já jogadas e quem é o distribuidor.
3. Se o jogador pedir, o sistema mostra o histórico das rodadas anteriores.

---

### UC09: Reiniciar Partida
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador |
| **Pré-condições** | A partida anterior terminou (alguém chegou a 12 pontos). |
| **Pós-condições** | Nova partida criada com placar zerado. |
| **RN / RF** | RN09, RN11 / RF25, RF26 |

**Fluxo principal**
1. O sistema mostra o resultado final: vencedor, placar e número de rodadas.
2. O sistema oferece as opções "Nova partida" e "Sair".
3. O jogador escolhe "Nova partida".
4. O sistema pergunta se os nomes devem ser mantidos.
5. O fluxo segue para **UC01**, a partir do passo 5 se os nomes forem mantidos.

**Fluxos alternativos**
- **A1. Sair:** no passo 3, o jogador escolhe "Sair" e o sistema volta ao menu principal ou fecha.

---

### UC10: Distribuir Cartas *(incluído, executado pelo sistema)*
**Fluxo principal**
1. O sistema junta as 40 cartas e embaralha (Fisher–Yates).
2. O sistema dá 3 cartas para cada jogador, de forma alternada, começando pelo jogador "mão".
3. O sistema vira a próxima carta (a vira) e calcula a manilha (RN12).
4. O sistema verifica a pontuação:
   - se só um jogador tem 11 pontos, segue para **UC07**;
   - se os dois têm 11 pontos, marca a rodada como mão de ferro (RN15);
   - nos outros casos, a rodada vale 1 ponto.
5. O sistema define o jogador "mão" como o primeiro a jogar.

### UC11: Apurar Mão *(incluído)*
**Fluxo principal**
1. O sistema calcula a força de cada carta jogada (RN12 e RN16).
2. Vence a carta de maior força. Se as forças forem iguais, a mão fica empatada.
3. O sistema registra o resultado da mão e mostra os dois jogadores.

### UC12: Encerrar Rodada e Pontuar *(incluído)*
**Fluxo principal**
1. O sistema identifica o vencedor e os pontos, seja pelas mãos (RN13), por recusa (RN07) ou pela decisão na mão de onze (RN14).
2. O sistema soma os pontos ao vencedor, com limite de 12.
3. O sistema grava a rodada no histórico.
4. Se alguém chegou a 12 pontos, encerra a partida e segue para **UC09**, passo 1.
5. Se não, troca o distribuidor e executa **UC10**.
