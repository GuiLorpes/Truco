# Truco Paulista (2 jogadores): documentação de análise do sistema

> **Disciplina:** Análise de Sistemas de Software
> **Escopo:** jogo digital de Truco Paulista para **2 jogadores** (um contra um)
> **Notação dos diagramas:** [Mermaid](https://mermaid.js.org/), que o VS Code (com a extensão *Markdown Preview Mermaid Support*), o GitHub e o GitLab renderizam. O diagrama de casos de uso também tem uma versão em PlantUML com a notação UML padrão.

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Glossário](#2-glossário)
3. [Regras de negócio](#3-regras-de-negócio)
4. [Requisitos funcionais](#4-requisitos-funcionais)
5. [Requisitos não funcionais](#5-requisitos-não-funcionais)
6. [Casos de uso](#6-casos-de-uso)
7. [Diagrama de casos de uso](#7-diagrama-de-casos-de-uso)
8. [Diagramas de sequência](#8-diagramas-de-sequência)
9. [Mapas de fluxo](#9-mapas-de-fluxo)
10. [Diagrama de classes](#10-diagrama-de-classes)
11. [Diagrama de entidades (MER)](#11-diagrama-de-entidades-mer)
12. [Matrizes de rastreabilidade](#12-matrizes-de-rastreabilidade)

---

## 1. Visão geral

### 1.1 Objetivo

Desenvolver um sistema que permita a dois jogadores disputarem uma partida de **Truco Paulista** seguindo as regras tradicionais da modalidade: baralho de 40 cartas, **vira** e **manilha**, pedidos de truco (3, 6, 9 e 12 pontos), **mão de onze** e **mão de ferro**. O sistema faz o papel do "juiz" da mesa: embaralha, distribui, valida jogadas, apura as mãos e mantém o placar.

### 1.2 Premissas

| # | Premissa |
|---|----------|
| P1 | A partida é disputada por **2 jogadores humanos** no **mesmo dispositivo**, que se revezam. Entre uma vez e outra, o sistema mostra uma tela de passagem de vez para que um jogador não veja as cartas do outro. A arquitetura deve permitir trocar esse modo por um jogo em rede ou contra o computador no futuro. |
| P2 | Como não há duplas, todas as regras que falam em "dupla" valem para o **jogador individual**. |
| P3 | Por ser um jogo de dois, não há "corte" do baralho: o embaralhamento é feito pelo sistema. |
| P4 | A partida termina quando um jogador chega a **12 pontos**. |

### 1.3 Fora do escopo

- Partidas de 4 jogadores (duplas). O modelo foi pensado para comportar essa extensão depois (ver RNF08).
- Outras modalidades (Truco Mineiro, Gaúcho/Espanhol).
- Sinais entre parceiros, chat, apostas com dinheiro.

---

## 2. Glossário

| Termo | Significado |
|-------|-------------|
| **Partida** | Disputa completa entre os dois jogadores, que termina quando um deles chega a 12 pontos. |
| **Rodada** | Cada distribuição de cartas (3 para cada jogador). Vale de 1 a 12 pontos e tem até 3 mãos. |
| **Mão** | Cada disputa dentro da rodada (também chamada de "vaza"), na qual cada jogador baixa uma carta. Quem vence 2 mãos vence a rodada. |
| **Cartas na mão** | As cartas que o jogador tem consigo. No modelo de classes recebem o nome `cartasNaMao` para não confundir com a classe `Mao` (a disputa). |
| **Distribuidor ("pé")** | Jogador que dá as cartas na rodada. A função alterna a cada rodada. |
| **Jogador "mão"** | O outro jogador (não distribuidor), que abre a primeira mão da rodada. |
| **Vira** | Carta virada para cima depois da distribuição. Ela define a manilha. |
| **Manilha** | As quatro cartas cujo valor vem logo depois da vira na hierarquia. São as cartas mais fortes da rodada. |
| **Zap / Copas / Espadilha / Pica-fumo** | Nomes das manilhas de Paus, Copas, Espadas e Ouros, da mais forte para a mais fraca. |
| **Truco / Seis / Nove / Doze** | Níveis de aposta que fazem a rodada valer 3, 6, 9 ou 12 pontos. |
| **Correr** | Recusar um pedido de truco ou desistir da mão de onze. |
| **Carta encoberta** | Carta jogada virada para baixo. Não tem valor e perde para qualquer carta aberta. |
| **Empate ("cangar")** | Quando as duas cartas de uma mão têm a mesma força. |
| **Mão de onze** | Rodada em que só um dos jogadores tem 11 pontos. |
| **Mão de ferro** | Rodada em que os dois jogadores têm 11 pontos. |

---

## 3. Regras de negócio

> As regras RN01 a RN11 adaptam o documento original (`truco.md`) ao Truco Paulista com 2 jogadores. As regras RN12 a RN17 são exclusivas da modalidade paulista.

### RN01: Formação dos jogadores
- A partida tem **exatamente 2 jogadores**, que se enfrentam individualmente.
- Cada jogador é identificado por um **nome**, que não pode ficar vazio, e os dois nomes devem ser diferentes.
- Os jogadores se sentam em lados opostos da mesa e jogam de forma alternada.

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
- O jogador que fez o último pedido aceito **não pode pedir o próximo nível**. Só o adversário pode aumentar, e só na vez dele ou ao responder a um pedido.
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
- A rodada termina quando: (a) um jogador já tem o resultado garantido nas mãos; (b) alguém recusa um pedido de truco; (c) o jogador com 11 pontos corre da mão de onze; ou (d) as 3 mãos empatam.
- O sistema soma os pontos ao vencedor e, se ninguém tiver chegado a 12, começa uma nova rodada (RN04).

### RN09: Encerramento da partida
- A partida termina quando um jogador chega a **12 pontos**. A pontuação final fica limitada a 12, mesmo que a soma passe disso.
- Esse jogador é declarado **vencedor**.
- O resultado final (placar, vencedor e número de rodadas) é mostrado aos dois jogadores.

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
- Vale quando **só um** dos jogadores tem **11 pontos**.
- Antes de qualquer jogada, esse jogador vê as próprias cartas e decide:
  - **Jogar**: a rodada vale **3 pontos**.
  - **Correr**: o adversário ganha **1 ponto** e a rodada termina.
- Na mão de onze **não se pode pedir truco**.

### RN15: Mão de ferro
- Vale quando **os dois** jogadores têm **11 pontos**.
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
- As cartas abertas na mesa, a vira, a manilha, o valor da rodada e o placar ficam visíveis para os dois jogadores.

---

## 4. Requisitos funcionais

| ID | Requisito | Prioridade | RN |
|----|-----------|------------|----|
| RF01 | O sistema deve permitir informar o nome dos 2 jogadores antes de começar a partida. | Alta | RN01 |
| RF02 | O sistema deve permitir começar uma nova partida com placar 0 x 0. | Alta | RN09, RN11 |
| RF03 | O sistema deve sortear o primeiro distribuidor e alternar a função a cada rodada. | Alta | RN04 |
| RF04 | O sistema deve montar o baralho de 40 cartas, sem 8, 9, 10 e curingas. | Alta | RN02 |
| RF05 | O sistema deve embaralhar o baralho de forma aleatória e uniforme antes de cada rodada. | Alta | RN03 |
| RF06 | O sistema deve distribuir 3 cartas para cada jogador e virar a vira. | Alta | RN03 |
| RF07 | O sistema deve calcular e mostrar a manilha a partir da vira. | Alta | RN12 |
| RF08 | O sistema deve mostrar as cartas na mão apenas para o jogador da vez, com uma tela de passagem de vez entre os turnos. | Alta | RN03, RN17 |
| RF09 | O sistema deve controlar e indicar de quem é a vez. | Alta | RN04, RN10 |
| RF10 | O sistema deve permitir que o jogador da vez jogue uma carta aberta. | Alta | RN05 |
| RF11 | O sistema deve permitir jogar carta encoberta a partir da 2ª mão. | Média | RN16 |
| RF12 | O sistema deve validar cada jogada e recusar as inválidas com uma mensagem explicativa. | Alta | RN10 |
| RF13 | O sistema deve apurar o vencedor de cada mão pela força das cartas. | Alta | RN05, RN12 |
| RF14 | O sistema deve aplicar as regras de desempate para definir o vencedor da rodada. | Alta | RN13 |
| RF15 | O sistema deve permitir que o jogador da vez peça truco quando a regra permitir. | Alta | RN06 |
| RF16 | O sistema deve permitir que o adversário aceite, recuse ou aumente o pedido (Seis, Nove, Doze). | Alta | RN06 |
| RF17 | O sistema deve controlar o nível da aposta e quem pode pedir o próximo nível. | Alta | RN06 |
| RF18 | O sistema deve encerrar a rodada e dar os pontos certos quando um pedido for recusado. | Alta | RN07, RN08 |
| RF19 | O sistema deve atualizar o placar ao fim de cada rodada. | Alta | RN07, RN08 |
| RF20 | O sistema deve mostrar o tempo todo o placar, a vira, a manilha, o valor da rodada, as cartas na mesa e o resultado das mãos já jogadas. | Alta | RN17 |
| RF21 | O sistema deve identificar a mão de onze e pedir a decisão de jogar ou correr ao jogador com 11 pontos. | Alta | RN14 |
| RF22 | O sistema deve identificar a mão de ferro e conduzi-la com as cartas ocultas para os dois jogadores. | Média | RN15 |
| RF23 | O sistema deve bloquear o pedido de truco na mão de onze e na mão de ferro. | Alta | RN06, RN14, RN15 |
| RF24 | O sistema deve detectar o fim da partida quando um jogador chegar a 12 pontos. | Alta | RN09 |
| RF25 | O sistema deve mostrar o resultado final da partida. | Alta | RN09 |
| RF26 | O sistema deve oferecer a opção de nova partida ao fim do jogo. | Média | RN11 |
| RF27 | O sistema deve registrar o histórico das rodadas (vira, jogadas, apostas, vencedor e pontos) para consulta durante a partida. | Baixa | RN08 |
| RF28 | O sistema deve permitir consultar as regras do jogo durante a partida. | Baixa | — |

---

## 5. Requisitos não funcionais

Os requisitos estão organizados pelas características de qualidade da norma ISO/IEC 25010.

| ID | Categoria | Requisito | Critério de aceitação |
|----|-----------|-----------|-----------------------|
| RNF01 | Usabilidade | A interface deve deixar claro de quem é a vez e quais ações estão disponíveis (jogar, pedir truco, responder). | Botões de ações proibidas ficam desabilitados, e um usuário novo consegue jogar uma rodada sem ajuda. |
| RNF02 | Usabilidade / Acessibilidade | Os naipes devem ser identificados por símbolo e texto, não só por cor, e o contraste deve seguir o nível AA da WCAG 2.1. | Contraste mínimo de 4,5:1, e cada carta mostra valor e símbolo do naipe. |
| RNF03 | Desempenho | As ações do jogador devem ter resposta visual rápida. | Tempo de resposta menor que 200 ms em um computador comum. |
| RNF04 | Confiabilidade | O embaralhamento deve ser uniforme e imprevisível. | Uso do algoritmo Fisher–Yates com gerador aleatório adequado. Um teste estatístico com 100 mil embaralhamentos não mostra viés relevante. |
| RNF05 | Segurança / Integridade | O estado do jogo (baralho e cartas dos jogadores) só pode ser alterado pelas regras do domínio. A interface recebe apenas o estado que cada jogador pode ver. | A camada de apresentação não tem acesso à ordem do baralho nem às cartas do adversário. |
| RNF06 | Manutenibilidade | As regras do jogo devem ficar isoladas em uma camada de domínio, separada da interface (MVC ou arquitetura em camadas). | Nenhuma regra de negócio dentro de componentes de interface. |
| RNF07 | Testabilidade | As regras de domínio devem ter testes unitários automatizados, e o embaralhamento deve aceitar uma semente fixa para os testes. | Cobertura de pelo menos 80% nas classes de domínio, e todos os cenários da RN13 testados. |
| RNF08 | Extensibilidade | O modelo deve permitir incluir depois o modo de 4 jogadores (duplas), jogo em rede ou adversário controlado pelo computador sem reescrever as regras. | Jogadores representados por uma abstração, e regras que não dependem do número fixo de 2. |
| RNF09 | Portabilidade | O sistema deve rodar em Windows e Linux, ou em um navegador moderno (Chrome, Firefox ou Edge) se a versão for web. | Execução validada nas plataformas-alvo. |
| RNF10 | Disponibilidade | O jogo deve funcionar sem internet. | Partida completa jogada com a rede desligada. |
| RNF11 | Localização | Toda a interface e as mensagens devem estar em português do Brasil. | Nenhum texto em outro idioma visível ao usuário. |
| RNF12 | Recuperabilidade | Se o aplicativo fechar sem querer, a partida em andamento pode ser retomada (opcional). | Estado salvo ao fim de cada mão. |

---

## 6. Casos de uso

### 6.1 Atores

| Ator | Tipo | Descrição |
|------|------|-----------|
| **Jogador** | Primário (humano) | Participa da partida. Em cada momento ele pode estar em um de dois papéis: **jogador da vez**, que joga carta ou pede truco, e **adversário**, que responde ao truco. |
| **Sistema (Juiz)** | Interno | Embaralha, distribui, valida, apura e pontua. Aparece nos casos de uso incluídos (UC10 a UC12), que não são acionados diretamente pelo jogador. |

### 6.2 Lista de casos de uso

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

### 6.3 Especificações

#### UC01: Iniciar Partida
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

#### UC02: Jogar Carta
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

#### UC03: Jogar Carta Encoberta *(estende UC02)*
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

#### UC04: Pedir Truco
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

#### UC05: Responder Truco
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

#### UC06: Aumentar Aposta *(estende UC05)*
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

#### UC07: Decidir Mão de Onze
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

#### UC08: Consultar Placar e Mesa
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

#### UC09: Reiniciar Partida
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

#### UC10: Distribuir Cartas *(incluído, executado pelo sistema)*
**Fluxo principal**
1. O sistema junta as 40 cartas e embaralha (Fisher–Yates).
2. O sistema dá 3 cartas para cada jogador, de forma alternada, começando pelo jogador "mão".
3. O sistema vira a próxima carta (a vira) e calcula a manilha (RN12).
4. O sistema verifica a pontuação:
   - se só um jogador tem 11 pontos, segue para **UC07**;
   - se os dois têm 11 pontos, marca a rodada como mão de ferro (RN15);
   - nos outros casos, a rodada vale 1 ponto.
5. O sistema define o jogador "mão" como o primeiro a jogar.

#### UC11: Apurar Mão *(incluído)*
**Fluxo principal**
1. O sistema calcula a força de cada carta jogada (RN12 e RN16).
2. Vence a carta de maior força. Se as forças forem iguais, a mão fica empatada.
3. O sistema registra o resultado da mão e mostra os dois jogadores.

#### UC12: Encerrar Rodada e Pontuar *(incluído)*
**Fluxo principal**
1. O sistema identifica o vencedor e os pontos, seja pelas mãos (RN13), por recusa (RN07) ou pela decisão na mão de onze (RN14).
2. O sistema soma os pontos ao vencedor, com limite de 12.
3. O sistema grava a rodada no histórico.
4. Se alguém chegou a 12 pontos, encerra a partida e segue para **UC09**, passo 1.
5. Se não, troca o distribuidor e executa **UC10**.

---

## 7. Diagrama de casos de uso

### 7.1 Versão em Mermaid

```mermaid
flowchart LR
    J(("🧑 Jogador"))

    subgraph SIS["Sistema: Truco Paulista (2 jogadores)"]
        direction TB
        UC01(["UC01 Iniciar Partida"])
        UC02(["UC02 Jogar Carta"])
        UC03(["UC03 Jogar Carta Encoberta"])
        UC04(["UC04 Pedir Truco"])
        UC05(["UC05 Responder Truco"])
        UC06(["UC06 Aumentar Aposta"])
        UC07(["UC07 Decidir Mão de Onze"])
        UC08(["UC08 Consultar Placar e Mesa"])
        UC09(["UC09 Reiniciar Partida"])
        UC10(["UC10 Distribuir Cartas"])
        UC11(["UC11 Apurar Mão"])
        UC12(["UC12 Encerrar Rodada e Pontuar"])
    end

    J --- UC01
    J --- UC02
    J --- UC04
    J --- UC05
    J --- UC07
    J --- UC08
    J --- UC09

    UC01 -.->|"«include»"| UC10
    UC02 -.->|"«include»"| UC11
    UC02 -.->|"«include»"| UC12
    UC05 -.->|"«include»"| UC12
    UC07 -.->|"«include»"| UC12
    UC09 -.->|"«include»"| UC01
    UC12 -.->|"«include»"| UC10
    UC03 -.->|"«extend»"| UC02
    UC06 -.->|"«extend»"| UC05
```

### 7.2 Versão em PlantUML (notação UML padrão)

<details>
<summary>Mostrar código PlantUML</summary>

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Jogador" as J
actor "Jogador da vez" as JV
actor "Adversário" as AD
JV -|> J
AD -|> J

rectangle "Sistema: Truco Paulista (2 jogadores)" {
  usecase "UC01 Iniciar Partida" as UC01
  usecase "UC02 Jogar Carta" as UC02
  usecase "UC03 Jogar Carta Encoberta" as UC03
  usecase "UC04 Pedir Truco" as UC04
  usecase "UC05 Responder Truco" as UC05
  usecase "UC06 Aumentar Aposta" as UC06
  usecase "UC07 Decidir Mão de Onze" as UC07
  usecase "UC08 Consultar Placar e Mesa" as UC08
  usecase "UC09 Reiniciar Partida" as UC09
  usecase "UC10 Distribuir Cartas" as UC10
  usecase "UC11 Apurar Mão" as UC11
  usecase "UC12 Encerrar Rodada e Pontuar" as UC12
}

J --> UC01
J --> UC08
J --> UC09
J --> UC07
JV --> UC02
JV --> UC04
AD --> UC05

UC01 ..> UC10 : <<include>>
UC02 ..> UC11 : <<include>>
UC02 ..> UC12 : <<include>>
UC05 ..> UC12 : <<include>>
UC07 ..> UC12 : <<include>>
UC09 ..> UC01 : <<include>>
UC12 ..> UC10 : <<include>>
UC03 ..> UC02 : <<extend>>
UC06 ..> UC05 : <<extend>>
@enduml
```

</details>

---

## 8. Diagramas de sequência

> Os participantes seguem as classes do [Diagrama de classes](#10-diagrama-de-classes). `InterfaceJogo` é a camada de apresentação e `ControladorPartida` é o ponto de entrada da camada de domínio.

### SD01: Iniciar partida e distribuir cartas (UC01 e UC10)

```mermaid
sequenceDiagram
    autonumber
    actor J as Jogador
    participant UI as InterfaceJogo
    participant C as ControladorPartida
    participant P as Partida
    participant PL as Placar
    participant B as Baralho
    participant R as Rodada

    J->>UI: Nova partida (nome1, nome2)
    UI->>C: iniciarPartida(nome1, nome2)
    alt nomes inválidos
        C-->>UI: ErroValidacao
        UI-->>J: Exibe mensagem de erro
    else nomes válidos
        C->>P: new Partida(jogador1, jogador2)
        P->>PL: zerar()
        P->>P: sortearDistribuidor()
        C->>P: iniciarNovaRodada()
        P->>B: montar()
        P->>B: embaralhar()
        P->>R: new Rodada(numero, distribuidor, tipo)
        P->>R: iniciar(baralho)
        loop 3 vezes, alternando os jogadores
            R->>B: distribuir(1)
            B-->>R: carta
        end
        R->>B: virarCarta()
        B-->>R: vira
        R->>R: manilha = vira.valor.proximo()
        R->>R: definirTipo(placar)
        R-->>P: rodada pronta
        P-->>C: rodada
        C-->>UI: EstadoVisivel(jogadorMao)
        UI-->>J: Tela de passagem de vez para o jogador "mão"
    end
```

### SD02: Jogar carta e apurar mão (UC02, UC11 e UC12)

```mermaid
sequenceDiagram
    autonumber
    actor J as Jogador da vez
    participant UI as InterfaceJogo
    participant C as ControladorPartida
    participant V as ValidadorJogada
    participant R as Rodada
    participant JG as Jogador
    participant M as Mao
    participant P as Partida
    participant PL as Placar

    J->>UI: Seleciona carta (aberta ou encoberta)
    UI->>C: jogarCarta(jogadorId, carta, encoberta)
    C->>V: validarJogada(rodada, jogador, carta, encoberta)
    alt jogada inválida
        V-->>C: ErroValidacao(motivo)
        C-->>UI: erro(motivo)
        UI-->>J: Exibe motivo
    else jogada válida
        V-->>C: ok
        C->>R: registrarJogada(jogador, carta, encoberta)
        R->>JG: removerCarta(carta)
        R->>M: adicionarJogada(new Jogada(...))
        alt mão ainda incompleta
            R->>R: passarVez()
        else as duas cartas na mesa
            R->>M: apurar(manilha)
            M-->>R: vencedor ou empate
            R->>R: verificarVencedorRodada()
            alt rodada definida
                R-->>C: ResultadoRodada(vencedor, pontos)
                C->>P: finalizarRodada(resultado)
                P->>PL: adicionarPontos(vencedor, pontos)
                P->>P: verificarFimDePartida()
                alt alguém chegou a 12
                    P-->>C: partida finalizada
                    C-->>UI: ResultadoFinal
                    UI-->>J: Tela de vencedor (ver SD05)
                else partida continua
                    P->>P: alternarDistribuidor()
                    P->>P: iniciarNovaRodada()
                end
            else rodada indefinida
                R->>R: novaMao(iniciante)
            end
        end
        C-->>UI: EstadoVisivel(proximoJogador)
        UI-->>J: Atualiza mesa e mostra passagem de vez
    end
```

### SD03: Pedir truco e responder (UC04, UC05 e UC06)

```mermaid
sequenceDiagram
    autonumber
    actor J1 as Jogador da vez
    actor J2 as Adversário
    participant UI as InterfaceJogo
    participant C as ControladorPartida
    participant R as Rodada
    participant A as Aposta
    participant P as Partida

    J1->>UI: Clica em "Truco!"
    UI->>C: pedirTruco(jogador1)
    C->>R: podePedirTruco(jogador1)
    R->>A: podeAumentar(jogador1)
    A-->>R: true
    R-->>C: true
    C->>A: solicitar(jogador1)
    A->>A: nivelProposto = nivel.proximo()
    C->>R: estado = AGUARDANDO_RESPOSTA_TRUCO
    C-->>UI: pedido pendente para jogador2
    UI-->>J2: Passagem de vez com "Truco! Aceitar, correr ou aumentar?"

    loop enquanto houver aumento
        alt Aceitar
            J2->>UI: Aceitar
            UI->>C: responderTruco(jogador2, ACEITAR)
            C->>A: aceitar()
            A->>A: nivel = nivelProposto e ultimoProponente = solicitante
            C->>R: estado = EM_ANDAMENTO
            C-->>UI: vez volta ao jogador da vez
            UI-->>J1: Continua a jogada (valor atualizado)
        else Correr
            J2->>UI: Correr
            UI->>C: responderTruco(jogador2, RECUSAR)
            C->>A: recusar()
            A-->>C: pontos = nivel.valor (valor antes do pedido)
            C->>R: encerrarPorRecusa(solicitante, pontos)
            R-->>C: ResultadoRodada
            C->>P: finalizarRodada(resultado)
            C-->>UI: rodada encerrada
        else Aumentar
            J2->>UI: Seis, Nove ou Doze
            UI->>C: responderTruco(jogador2, AUMENTAR)
            C->>A: aumentar(jogador2)
            A->>A: nivel = nivelProposto e nivelProposto = proximo()
            A->>A: solicitante = jogador2
            C-->>UI: pedido pendente para jogador1
            UI-->>J1: "Seu adversário pediu SEIS!"
            Note over J1,J2: Os papéis se invertem e quem responde agora é J1
        end
    end
```

### SD04: Mão de onze (UC07)

```mermaid
sequenceDiagram
    autonumber
    actor J as Jogador com 11
    participant UI as InterfaceJogo
    participant C as ControladorPartida
    participant P as Partida
    participant R as Rodada
    participant PL as Placar

    P->>R: iniciar(baralho)
    R->>R: definirTipo(placar) retorna MAO_DE_ONZE
    R->>R: estado = AGUARDANDO_DECISAO_ONZE
    C-->>UI: EstadoVisivel(jogadorCom11, cartas, vira)
    UI-->>J: "Mão de onze: jogar ou correr?"
    alt Jogar
        J->>UI: Jogar
        UI->>C: decidirMaoDeOnze(jogador, true)
        C->>R: aceitarMaoDeOnze()
        R->>R: valor = 3 e trucoBloqueado = true
        R->>R: estado = EM_ANDAMENTO
        C-->>UI: rodada iniciada (segue SD02)
    else Correr
        J->>UI: Correr
        UI->>C: decidirMaoDeOnze(jogador, false)
        C->>R: recusarMaoDeOnze()
        R-->>C: ResultadoRodada(adversario, 1)
        C->>P: finalizarRodada(resultado)
        P->>PL: adicionarPontos(adversario, 1)
        P->>P: alternarDistribuidor() e iniciarNovaRodada()
    end
```

### SD05: Fim da partida e reinício (UC09)

```mermaid
sequenceDiagram
    autonumber
    actor J as Jogador
    participant UI as InterfaceJogo
    participant C as ControladorPartida
    participant P as Partida
    participant PL as Placar

    P->>PL: alguemVenceu(12)
    PL-->>P: true
    P->>P: estado = FINALIZADA
    P-->>C: obterVencedor()
    C-->>UI: ResultadoFinal(vencedor, placar, totalRodadas)
    UI-->>J: Tela de resultado com opções Nova partida e Sair
    alt Nova partida
        J->>UI: Nova partida (manter nomes?)
        UI->>C: reiniciarPartida(manterNomes)
        C->>P: reiniciar()
        P->>PL: zerar()
        P->>P: historico.limpar() e sortearDistribuidor()
        P->>P: iniciarNovaRodada()
        C-->>UI: EstadoVisivel(jogadorMao)
        UI-->>J: Nova partida iniciada
    else Sair
        J->>UI: Sair
        UI-->>J: Volta ao menu principal
    end
```

---

## 9. Mapas de fluxo

### FL01: Fluxo geral da partida

```mermaid
flowchart TD
    INI([Início]) --> NOMES[/Informar nomes dos jogadores/]
    NOMES --> VAL{Nomes válidos?}
    VAL -- Não --> NOMES
    VAL -- Sim --> ZERA[Placar 0 x 0<br/>Sortear distribuidor]
    ZERA --> DIST[Embaralhar e distribuir 3 cartas<br/>Virar a vira e calcular a manilha]
    DIST --> TIPO{Pontuação atual?}
    TIPO -- "Só um com 11" --> ONZE[[Fluxo Mão de Onze, FL05]]
    TIPO -- "Os dois com 11" --> FERRO[Mão de ferro<br/>cartas ocultas, vale 1]
    TIPO -- "Outros casos" --> NORMAL[Rodada normal<br/>vale 1]
    ONZE --> JOGAR
    FERRO --> JOGAR
    NORMAL --> JOGAR[[Disputar rodada, FL02]]
    JOGAR --> PONTUA[Somar pontos ao vencedor da rodada]
    PONTUA --> FIM12{Alguém chegou a 12?}
    FIM12 -- Não --> ALT[Alternar distribuidor] --> DIST
    FIM12 -- Sim --> RES[/Exibir resultado final/]
    RES --> NOVA{Nova partida?}
    NOVA -- Sim --> MANTER{Manter nomes?}
    MANTER -- Sim --> ZERA
    MANTER -- Não --> NOMES
    NOVA -- Não --> FIM([Fim])
```

### FL02: Fluxo da rodada (mãos e jogadas)

```mermaid
flowchart TD
    A([Início da rodada]) --> B[Mão 1<br/>abre o jogador não distribuidor]
    B --> C[Passagem de vez<br/>mostra as cartas do jogador da vez]
    C --> D{Ação do jogador}
    D -- "Pedir truco" --> T[[Fluxo do truco, FL04]]
    T --> TR{Resultado do truco}
    TR -- "Aceito" --> D
    TR -- "Recusado" --> FIMR([Rodada encerrada<br/>pontos para quem pediu])
    D -- "Jogar carta" --> E{Jogada válida?<br/>RN10}
    E -- Não --> ERR[/Mostrar motivo/] --> D
    E -- Sim --> F[Carta vai para a mesa]
    F --> G{Os dois já jogaram<br/>nesta mão?}
    G -- Não --> H[Passar a vez ao adversário] --> C
    G -- Sim --> I[Comparar forças<br/>manilha, naipe, encoberta]
    I --> J{Resultado da mão}
    J -- "Vitória de um jogador" --> K[Registrar vencedor da mão]
    J -- "Forças iguais" --> L[Registrar empate]
    K --> M[[Verificar vencedor da rodada, FL03]]
    L --> M
    M --> N{Rodada definida?}
    N -- Sim --> FIMV([Rodada encerrada<br/>pontos = valor da aposta])
    N -- Não --> O[Próxima mão<br/>abre o vencedor da anterior ou<br/>quem abriu a mão empatada]
    O --> C
```

### FL03: Vencedor da rodada (desempate, RN13)

```mermaid
flowchart TD
    S([Após apurar a mão N]) --> Q1{N = 1?}
    Q1 -- Sim --> CONT([Rodada continua])

    Q1 -- Não --> Q2{N = 2?}
    Q2 -- Sim --> M1{Resultado da mão 1}
    M1 -- "Empate" --> M2a{Resultado da mão 2}
    M2a -- "Empate" --> CONT
    M2a -- "Vitória de X" --> WX([X vence a rodada])
    M1 -- "Vitória de A" --> M2b{Resultado da mão 2}
    M2b -- "Vitória de A" --> WA([A vence a rodada])
    M2b -- "Empate" --> WA
    M2b -- "Vitória de B" --> CONT

    Q2 -- "Não (N = 3)" --> M3{Resultado da mão 3}
    M3 -- "Vitória de X" --> WX3([X vence a rodada])
    M3 -- "Empate" --> P1{Alguém venceu a mão 1?}
    P1 -- "Sim, A" --> WA3([A vence a rodada])
    P1 -- "Não" --> NING([Ninguém pontua<br/>nova rodada])
```

### FL04: Fluxo do truco (RN06 e RN07)

```mermaid
flowchart TD
    A([Jogador da vez clica em Truco]) --> B{Pedido permitido?}
    B -- "Não: mão de onze ou ferro,<br/>valor 12, aposta dele mesmo<br/>ou já jogou na mão" --> BX[/Ação bloqueada/] --> Z([Volta à jogada])
    B -- Sim --> C[Proposta = próximo nível<br/>3, 6, 9 ou 12]
    C --> D[Jogo pausado<br/>passagem de vez ao adversário]
    D --> E{Resposta}
    E -- Aceitar --> F[Valor da rodada = proposta<br/>último proponente = solicitante]
    F --> G([Vez volta ao jogador que estava jogando])
    E -- Correr --> H[Solicitante ganha o valor vigente<br/>1, 3, 6 ou 9]
    H --> I([Rodada encerrada])
    E -- Aumentar --> J{Proposta atual < 12?}
    J -- Não --> E
    J -- Sim --> K[Valor vigente = proposta atual<br/>nova proposta = próximo nível<br/>solicitante = quem aumentou]
    K --> L[Papéis invertidos<br/>passagem de vez]
    L --> E
```

### FL05: Mão de onze e mão de ferro (RN14 e RN15)

```mermaid
flowchart TD
    A([Cartas distribuídas]) --> B{Quantos jogadores têm 11?}
    B -- Nenhum --> N([Rodada normal])
    B -- Um --> C[Mostrar cartas e vira<br/>ao jogador com 11]
    C --> D{Jogar ou correr?}
    D -- Jogar --> E[Rodada vale 3<br/>truco bloqueado] --> R([Disputar rodada, FL02])
    D -- Correr --> F[Adversário ganha 1 ponto] --> X([Rodada encerrada])
    B -- Dois --> G[Mão de ferro<br/>cartas viradas para baixo para os dois]
    G --> H[Vale 1 ponto<br/>truco e encoberta bloqueados]
    H --> I[Jogador escolhe a posição da carta<br/>a carta é revelada na mesa]
    I --> J{Rodada definida?}
    J -- "Sim" --> W([Vencedor chega a 12 e vence a partida])
    J -- "Empate total" --> G
```

### FL06: Estados da rodada

```mermaid
stateDiagram-v2
    [*] --> Distribuindo
    Distribuindo --> AguardandoDecisaoOnze: só um jogador com 11
    Distribuindo --> EmAndamento: rodada normal ou mão de ferro
    AguardandoDecisaoOnze --> EmAndamento: jogar (vale 3)
    AguardandoDecisaoOnze --> Finalizada: correr (+1 adversário)
    EmAndamento --> AguardandoRespostaTruco: pedirTruco()
    AguardandoRespostaTruco --> EmAndamento: aceitar()
    AguardandoRespostaTruco --> AguardandoRespostaTruco: aumentar()
    AguardandoRespostaTruco --> Finalizada: recusar()
    EmAndamento --> EmAndamento: jogarCarta() sem vencedor
    EmAndamento --> Finalizada: vencedor definido ou empate total
    Finalizada --> [*]
```

---

## 10. Diagrama de classes

```mermaid
classDiagram
    direction LR

    class ControladorPartida {
        -Partida partida
        -ValidadorJogada validador
        +iniciarPartida(String nome1, String nome2) void
        +jogarCarta(int jogadorId, Carta carta, boolean encoberta) EstadoVisivel
        +pedirTruco(int jogadorId) void
        +responderTruco(int jogadorId, RespostaTruco resposta) void
        +decidirMaoDeOnze(int jogadorId, boolean jogar) void
        +consultarEstado(int jogadorId) EstadoVisivel
        +reiniciarPartida(boolean manterNomes) void
    }

    class Partida {
        -int id
        -int PONTOS_VITORIA = 12
        -EstadoPartida estado
        -Jogador distribuidor
        -LocalDateTime dataInicio
        +iniciar() void
        +sortearDistribuidor() void
        +alternarDistribuidor() void
        +iniciarNovaRodada() Rodada
        +finalizarRodada(ResultadoRodada r) void
        +verificarFimDePartida() boolean
        +obterVencedor() Jogador
        +reiniciar() void
    }

    class Jogador {
        -int id
        -String nome
        -List~Carta~ cartasNaMao
        +receberCarta(Carta c) void
        +possuiCarta(Carta c) boolean
        +removerCarta(Carta c) Carta
        +limparMao() void
    }

    class Placar {
        -Map~Jogador, int~ pontos
        +adicionarPontos(Jogador j, int pts) void
        +pontosDe(Jogador j) int
        +alguemVenceu(int alvo) boolean
        +jogadoresCom(int pts) List~Jogador~
        +zerar() void
    }

    class Baralho {
        -List~Carta~ cartas
        -Random gerador
        +montar() void
        +embaralhar() void
        +distribuir(int qtd) List~Carta~
        +virarCarta() Carta
    }

    class Carta {
        -Valor valor
        -Naipe naipe
        +ehManilha(Valor manilha) boolean
        +forca(Valor manilha) int
        +toString() String
    }

    class Rodada {
        -int numero
        -Carta vira
        -Valor manilha
        -TipoRodada tipo
        -EstadoRodada estado
        -Jogador jogadorDaVez
        -Jogador jogadorMao
        -Jogador vencedor
        +iniciar(Baralho b) void
        +definirTipo(Placar p) void
        +registrarJogada(Jogador j, Carta c, boolean enc) void
        +maoAtual() Mao
        +novaMao(Jogador iniciante) void
        +passarVez() void
        +verificarVencedorRodada() ResultadoRodada
        +podePedirTruco(Jogador j) boolean
        +encerrarPorRecusa(Jogador v, int pts) ResultadoRodada
        +aceitarMaoDeOnze() void
        +recusarMaoDeOnze() ResultadoRodada
        +valorEmJogo() int
    }

    class Mao {
        -int numero
        -Jogador iniciante
        -Jogador vencedor
        -boolean empatada
        +adicionarJogada(Jogada j) void
        +estaCompleta() boolean
        +apurar(Valor manilha) Jogador
    }

    class Jogada {
        -Jogador jogador
        -Carta carta
        -boolean encoberta
        -int ordem
        +forca(Valor manilha) int
    }

    class Aposta {
        -NivelAposta nivel
        -NivelAposta nivelProposto
        -Jogador solicitante
        -Jogador ultimoProponenteAceito
        -boolean pendente
        -boolean bloqueada
        +solicitar(Jogador j) void
        +aceitar() void
        +recusar() int
        +aumentar(Jogador j) void
        +podeAumentar(Jogador j) boolean
        +valorVigente() int
    }

    class ValidadorJogada {
        +validarJogada(Rodada r, Jogador j, Carta c, boolean enc) void
        -validarVez(Rodada r, Jogador j) void
        -validarPosse(Jogador j, Carta c) void
        -validarEncoberta(Rodada r, boolean enc) void
        -validarSemApostaPendente(Rodada r) void
    }

    class ResultadoRodada {
        -Jogador vencedor
        -int pontos
        -MotivoFimRodada motivo
    }

    class EstadoVisivel {
        -List~Carta~ minhasCartas
        -Carta vira
        -Valor manilha
        -List~Jogada~ mesa
        -int valorRodada
        -Map~String, int~ placar
        -List~String~ acoesPermitidas
    }

    class Valor {
        <<enumeration>>
        QUATRO = 1
        CINCO = 2
        SEIS = 3
        SETE = 4
        DAMA = 5
        VALETE = 6
        REI = 7
        AS = 8
        DOIS = 9
        TRES = 10
        +proximo() Valor
    }

    class Naipe {
        <<enumeration>>
        OUROS = 1
        ESPADAS = 2
        COPAS = 3
        PAUS = 4
    }

    class NivelAposta {
        <<enumeration>>
        NORMAL = 1
        TRUCO = 3
        SEIS = 6
        NOVE = 9
        DOZE = 12
        +proximo() NivelAposta
    }

    class TipoRodada {
        <<enumeration>>
        NORMAL
        MAO_DE_ONZE
        MAO_DE_FERRO
    }

    class EstadoRodada {
        <<enumeration>>
        DISTRIBUINDO
        AGUARDANDO_DECISAO_ONZE
        EM_ANDAMENTO
        AGUARDANDO_RESPOSTA_TRUCO
        FINALIZADA
    }

    class EstadoPartida {
        <<enumeration>>
        AGUARDANDO_INICIO
        EM_ANDAMENTO
        FINALIZADA
    }

    class RespostaTruco {
        <<enumeration>>
        ACEITAR
        RECUSAR
        AUMENTAR
    }

    class MotivoFimRodada {
        <<enumeration>>
        VITORIA_NAS_MAOS
        RECUSA_TRUCO
        CORREU_MAO_DE_ONZE
        EMPATE_TOTAL
    }

    ControladorPartida --> Partida : controla
    ControladorPartida --> ValidadorJogada : usa
    ControladorPartida ..> EstadoVisivel : produz
    Partida "1" o-- "2" Jogador : participantes
    Partida "1" *-- "1" Placar
    Partida "1" *-- "1" Baralho
    Partida "1" *-- "1..*" Rodada : histórico
    Baralho "1" o-- "40" Carta
    Rodada "1" *-- "1..3" Mao
    Rodada "1" *-- "1" Aposta
    Rodada --> "1" Carta : vira
    Rodada ..> ResultadoRodada : gera
    Mao "1" *-- "0..2" Jogada
    Jogada --> "1" Jogador
    Jogada --> "1" Carta
    Jogador "1" o-- "0..3" Carta : cartasNaMao
    Carta --> Valor
    Carta --> Naipe
    Aposta --> NivelAposta
    Rodada --> TipoRodada
    Rodada --> EstadoRodada
    Partida --> EstadoPartida
    ResultadoRodada --> MotivoFimRodada
    ControladorPartida ..> RespostaTruco
```

### 10.1 Responsabilidades das principais classes

| Classe | Responsabilidade |
|--------|------------------|
| `ControladorPartida` | Fachada entre a interface e o domínio. Recebe comandos e devolve um `EstadoVisivel` filtrado para cada jogador (RNF05). |
| `Partida` | Ciclo de vida da partida: rodadas, distribuidor, verificação dos 12 pontos e reinício. |
| `Rodada` | Ciclo de uma distribuição: vira, manilha, mãos, vez, tipo (normal, onze ou ferro) e regras de desempate (RN13). |
| `Mao` | Guarda as jogadas de uma disputa e calcula o vencedor ou o empate. |
| `Carta` | Calcula a própria força: `ehManilha ? 10 + naipe.ordem : valor.ordem` (RN12). |
| `Jogada` | Liga jogador e carta. Uma jogada encoberta tem força 0 (RN16). |
| `Aposta` | Máquina de estados do truco: níveis, quem pode aumentar e pontos em caso de recusa (RN06 e RN07). |
| `ValidadorJogada` | Concentra as verificações da RN10 e lança erros com mensagens claras. |
| `Baralho` | Monta as 40 cartas e embaralha com Fisher–Yates. Aceita semente fixa para testes (RNF07). |
| `Placar` | Guarda e atualiza a pontuação, com limite de 12. |

---

## 11. Diagrama de entidades (MER)

> Modelo para guardar o histórico das partidas (RF27) e, se for implementado, permitir retomar uma partida (RNF12). A tabela `CARTA` é um catálogo fixo com as 40 cartas.

```mermaid
erDiagram
    JOGADOR {
        int id PK
        varchar nome
        datetime criado_em
    }

    PARTIDA {
        int id PK
        datetime data_inicio
        datetime data_fim
        varchar estado "AGUARDANDO_INICIO | EM_ANDAMENTO | FINALIZADA"
        int vencedor_id FK
        int pontos_vitoria "padrão 12"
    }

    PARTICIPACAO {
        int partida_id PK, FK
        int jogador_id PK, FK
        int posicao "1 ou 2"
        int pontos_finais
    }

    CARTA {
        int id PK
        varchar valor "4,5,6,7,Q,J,K,A,2,3"
        varchar naipe "OUROS | ESPADAS | COPAS | PAUS"
        int ordem_valor "1 a 10"
        int ordem_naipe "1 a 4"
    }

    RODADA {
        int id PK
        int partida_id FK
        int numero
        int distribuidor_id FK
        int vira_id FK
        varchar manilha
        varchar tipo "NORMAL | MAO_DE_ONZE | MAO_DE_FERRO"
        int valor_final
        int vencedor_id FK "nulo se empate total"
        varchar motivo_fim
    }

    CARTA_DISTRIBUIDA {
        int rodada_id PK, FK
        int jogador_id PK, FK
        int carta_id PK, FK
        int posicao "1 a 3"
    }

    MAO {
        int id PK
        int rodada_id FK
        int numero "1 a 3"
        int iniciante_id FK
        int vencedor_id FK "nulo se empate"
        boolean empatada
    }

    JOGADA {
        int id PK
        int mao_id FK
        int jogador_id FK
        int carta_id FK
        boolean encoberta
        int ordem "1 ou 2"
    }

    EVENTO_APOSTA {
        int id PK
        int rodada_id FK
        int mao_numero
        int jogador_id FK
        varchar acao "PEDIR | ACEITAR | RECUSAR | AUMENTAR"
        int nivel "3, 6, 9 ou 12"
        datetime ocorrido_em
    }

    JOGADOR ||--o{ PARTICIPACAO : participa
    PARTIDA ||--|{ PARTICIPACAO : "tem 2"
    PARTIDA ||--|{ RODADA : contém
    JOGADOR ||--o{ RODADA : distribui
    CARTA ||--o{ RODADA : "é vira de"
    RODADA ||--|{ CARTA_DISTRIBUIDA : distribui
    JOGADOR ||--o{ CARTA_DISTRIBUIDA : recebe
    CARTA ||--o{ CARTA_DISTRIBUIDA : "é distribuída"
    RODADA ||--o{ MAO : "tem até 3"
    MAO ||--o{ JOGADA : "tem até 2"
    JOGADOR ||--o{ JOGADA : realiza
    CARTA ||--o{ JOGADA : "é jogada"
    RODADA ||--o{ EVENTO_APOSTA : registra
    JOGADOR ||--o{ EVENTO_APOSTA : executa
```

### 11.1 Restrições de integridade

| Restrição | Descrição |
|-----------|-----------|
| RI01 | `PARTICIPACAO` tem exatamente 2 registros por `PARTIDA`. |
| RI02 | `CARTA_DISTRIBUIDA` tem exatamente 3 cartas por jogador em cada rodada, e uma carta não se repete na mesma rodada nem é igual à vira. |
| RI03 | Cada `JOGADA.carta_id` precisa estar em `CARTA_DISTRIBUIDA` para o mesmo jogador e a mesma rodada (RN10). |
| RI04 | `MAO.numero` vai de 1 a 3 e é único dentro da rodada. |
| RI05 | `JOGADA.encoberta = true` só é aceita quando `MAO.numero >= 2` e `RODADA.tipo <> 'MAO_DE_FERRO'`. |
| RI06 | `EVENTO_APOSTA` não existe para rodadas do tipo `MAO_DE_ONZE` ou `MAO_DE_FERRO`. |
| RI07 | A soma de `valor_final` das rodadas vencidas por um jogador, com limite de 12, é igual a `PARTICIPACAO.pontos_finais`. |

---

## 12. Matrizes de rastreabilidade

### 12.1 Regras de negócio × Requisitos funcionais

| RN | Requisitos funcionais |
|----|-----------------------|
| RN01 Jogadores | RF01 |
| RN02 Baralho | RF04 |
| RN03 Distribuição | RF05, RF06, RF08 |
| RN04 Início e ordem | RF03, RF09 |
| RN05 Mãos | RF10, RF13 |
| RN06 Truco | RF15, RF16, RF17, RF23 |
| RN07 Pontuação | RF18, RF19 |
| RN08 Fim da rodada | RF18, RF19, RF27 |
| RN09 Fim da partida | RF02, RF24, RF25 |
| RN10 Validação | RF09, RF12 |
| RN11 Reinício | RF02, RF26 |
| RN12 Vira e manilha | RF07, RF13 |
| RN13 Desempate | RF14 |
| RN14 Mão de onze | RF21, RF23 |
| RN15 Mão de ferro | RF22, RF23 |
| RN16 Encoberta | RF11 |
| RN17 Sigilo | RF08, RF20 |

### 12.2 Casos de uso × Requisitos funcionais

| UC | Requisitos funcionais |
|----|-----------------------|
| UC01 Iniciar Partida | RF01, RF02, RF03 |
| UC02 Jogar Carta | RF08, RF09, RF10, RF12 |
| UC03 Jogar Carta Encoberta | RF11 |
| UC04 Pedir Truco | RF15, RF17, RF23 |
| UC05 Responder Truco | RF16, RF18 |
| UC06 Aumentar Aposta | RF16, RF17 |
| UC07 Decidir Mão de Onze | RF21, RF23 |
| UC08 Consultar Placar e Mesa | RF20, RF27, RF28 |
| UC09 Reiniciar Partida | RF25, RF26 |
| UC10 Distribuir Cartas | RF04, RF05, RF06, RF07, RF22 |
| UC11 Apurar Mão | RF13 |
| UC12 Encerrar Rodada e Pontuar | RF14, RF18, RF19, RF24 |

### 12.3 Casos de uso × Diagramas

| UC | Sequência | Fluxo |
|----|-----------|-------|
| UC01 e UC10 | SD01 | FL01 |
| UC02, UC03, UC11 e UC12 | SD02 | FL02, FL03 |
| UC04, UC05 e UC06 | SD03 | FL04 |
| UC07 | SD04 | FL05 |
| UC09 | SD05 | FL01 |
| Estados da rodada | — | FL06 |
