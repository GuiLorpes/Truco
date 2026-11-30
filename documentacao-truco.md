# Truco Paulista (equipes de 1 a 3 jogadores): documentação de análise do sistema

> **Disciplina:** Análise de Sistemas de Software
> **Escopo:** jogo digital de Truco Paulista para **duas equipes**, com **1, 2 ou 3 jogadores por equipe** (1x1, 2x2 ou 3x3)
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

Desenvolver um sistema que permita a duas equipes disputarem uma partida de **Truco Paulista** seguindo as regras tradicionais da modalidade: baralho de 40 cartas, **vira** e **manilha**, pedidos de truco (3, 6, 9 e 12 pontos), **mão de onze** e **mão de ferro**. Cada equipe tem a mesma quantidade de jogadores: um, dois ou três. O sistema faz o papel do "juiz" da mesa: embaralha, distribui, valida jogadas, apura as mãos por equipe e mantém o placar.

### 1.2 Premissas

| # | Premissa |
|---|----------|
| P1 | A partida é disputada por **duas equipes**, cada uma com 1, 2 ou 3 jogadores humanos, ou contra o computador, em igual quantidade. No modo local, os participantes se revezam no mesmo dispositivo; entre turnos, o sistema mostra uma tela de passagem de vez para preservar o sigilo das cartas. A arquitetura deve permitir trocar esse modo por um jogo em rede ou contra o computador no futuro. |
| P2 | O placar e a vitória pertencem à equipe; cada participante joga apenas na própria vez e usa as próprias cartas. |
| P3 | Não há "corte" do baralho: o embaralhamento é feito pelo sistema. |
| P4 | A partida termina quando uma equipe chega a **12 pontos**. |

### 1.3 Fora do escopo

- Outras modalidades (Truco Mineiro, Gaúcho/Espanhol).
- Sinais entre parceiros, chat, comunicação entre parceiros e apostas com dinheiro.

---

## 2. Glossário

| Termo | Significado |
|-------|-------------|
| **Equipe** | Grupo de 1, 2 ou 3 jogadores que disputa a partida contra outra equipe do mesmo tamanho. |
| **Partida** | Disputa completa entre duas equipes, que termina quando uma delas chega a 12 pontos. |
| **Rodada** | Cada distribuição de cartas (3 para cada jogador). Vale de 1 a 12 pontos e tem até 3 mãos. |
| **Mão** | Cada disputa dentro da rodada (também chamada de "vaza"), na qual cada jogador baixa uma carta, em ordem. A equipe cuja carta mais forte superar a mais forte da equipe rival vence a mão. |
| **Cartas na mão** | As cartas que o jogador tem consigo. No modelo de classes recebem o nome `cartasNaMao` para não confundir com a classe `Mao` (a disputa). |
| **Distribuidor ("pé")** | Jogador que dá as cartas na rodada. A função passa ao próximo jogador da mesa a cada rodada. |
| **Jogador "mão"** | Jogador seguinte ao distribuidor na ordem de jogo, que abre a primeira mão da rodada. |
| **Vira** | Carta virada para cima depois da distribuição. Ela define a manilha. |
| **Manilha** | As quatro cartas cujo valor vem logo depois da vira na hierarquia. São as cartas mais fortes da rodada. |
| **Zap / Copas / Espadilha / Pica-fumo** | Nomes das manilhas de Paus, Copas, Espadas e Ouros, da mais forte para a mais fraca. |
| **Truco / Seis / Nove / Doze** | Níveis de aposta que fazem a rodada valer 3, 6, 9 ou 12 pontos. |
| **Correr** | Recusar um pedido de truco ou desistir da mão de onze. |
| **Carta encoberta** | Carta jogada virada para baixo. Não tem valor e perde para qualquer carta aberta; seu valor não é revelado a nenhum outro participante. |
| **Empate ("cangar")** | Quando as cartas mais fortes das duas equipes em uma mão têm a mesma força. |
| **Mão de onze** | Rodada em que só uma das equipes tem 11 pontos. |
| **Mão de ferro** | Rodada em que as duas equipes têm 11 pontos. |

---

## 3. Regras de negócio

> As regras RN01 a RN11 definem o jogo por equipes de 1 a 3 jogadores. As regras RN12 a RN17 são exclusivas da modalidade paulista.

### RN01: Formação das equipes
- A partida tem **duas equipes**, cada uma com a mesma quantidade de jogadores: **1, 2 ou 3** (1x1, 2x2 ou 3x3).
- Cada equipe tem um nome não vazio e distinto. Cada jogador também tem nome não vazio e distinto dentro da partida, e pertence a exatamente uma equipe.
- Os jogadores se sentam alternadamente, de modo que participantes de equipes diferentes joguem em sequência.

### RN02: Baralho
- O baralho tem **40 cartas**: as cartas 8, 9, 10 e os curingas são retirados do baralho comum.
- Hierarquia das cartas **comuns**, da mais fraca para a mais forte:
  `4 < 5 < 6 < 7 < Q < J < K < A < 2 < 3`
- Hierarquia dos **naipes**, da mais fraca para a mais forte:
  `Ouros < Espadas < Copas < Paus`
- No Truco Paulista, **o naipe só conta para as manilhas** (RN12). Duas cartas comuns de mesmo valor (por exemplo, K♣ contra K♦) **empatam** (RN13).

### RN03: Distribuição das cartas
- O baralho é **embaralhado aleatoriamente** antes de cada rodada.
- Cada jogador recebe **3 cartas**, distribuídas uma por vez em ordem de jogo, começando pelo jogador "mão". A distribuição continua pelas equipes alternadas até todos receberem três cartas.
- Depois da distribuição, a carta seguinte do monte é virada para cima: é a **vira** (RN12).
- Um jogador **nunca pode ver** as cartas de outro participante, inclusive de seus companheiros de equipe.
- As cartas que sobram no monte não são usadas na rodada.

### RN04: Início da rodada e ordem de jogada
- No começo da partida, o sistema **sorteia** o primeiro distribuidor.
- A cada nova rodada, a função de distribuidor **passa ao próximo jogador** na ordem da mesa; a ordem dos participantes e das equipes permanece fixa durante a partida.
- Quem abre a **primeira mão** é o jogador seguinte ao distribuidor (o "mão").
- Nas mãos seguintes, abre o jogador da equipe vencedora que jogou a carta mais forte na mão anterior. Se mais de um companheiro empatou nessa força, abre o primeiro deles na ordem de jogo. Se a mão empatou entre equipes, abre quem também tinha iniciado a mão empatada.

### RN05: Disputa das mãos
- Cada rodada tem **até 3 mãos**.
- Em cada mão, cada participante baixa **uma carta**, seguindo a ordem da mesa; a mão termina após todos jogarem.
- Vence a mão a equipe cuja carta de **maior força** superar as cartas da equipe adversária (RN12). Se as maiores forças das equipes forem iguais, a mão empata.
- Vence a rodada a equipe que ganhar **2 mãos** ou quem levar vantagem pelas regras de desempate (RN13).
- A rodada pode acabar antes da 3ª mão quando o vencedor já estiver definido.

### RN06: Pedido de truco
- O jogador da vez pode pedir truco **antes de baixar sua carta**, em qualquer mão.
- Com o pedido, o jogo fica **pausado** até um jogador designado da equipe adversária responder:
  - **Aceitar**: a rodada passa a valer o nível pedido e o jogo continua de onde parou.
  - **Recusar (correr)**: a rodada termina e a equipe de quem pediu ganha os pontos da RN07.
  - **Aumentar**: o jogador que responde pede o próximo nível, e a equipe que pediu antes passa a responder por meio do próximo jogador designado.
- O respondente é o próximo jogador da equipe adversária na ordem da mesa. Após um aumento, responde o próximo jogador da outra equipe nessa mesma ordem.
- A sequência de níveis é **Truco (3), Seis (6), Nove (9), Doze (12)**.
- A equipe que fez o último pedido aceito **não pode pedir o próximo nível**. Só a equipe adversária pode aumentar, na vez de um de seus jogadores ou ao responder a um pedido.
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
| Truco recusado | 1 para a equipe que pediu |
| Seis recusado | 3 para a equipe que pediu |
| Nove recusado | 6 para a equipe que pediu |
| Doze recusado | 9 para a equipe que pediu |
| Mão de onze jogada | 3 |
| Mão de onze recusada | 1 para a equipe adversária |
| Mão de ferro | 1 |

- O placar é atualizado **ao fim de cada rodada**.
- Só a equipe vencedora da rodada recebe pontos.

### RN08: Encerramento da rodada
- A rodada termina quando: (a) uma equipe já tem o resultado garantido nas mãos; (b) alguém recusa um pedido de truco; (c) a equipe com 11 pontos corre da mão de onze; ou (d) as 3 mãos empatam.
- O sistema soma os pontos ao vencedor e, se ninguém tiver chegado a 12, começa uma nova rodada (RN04).

### RN09: Encerramento da partida
- A partida termina quando uma equipe chega a **12 pontos**. A pontuação final fica limitada a 12, mesmo que a soma passe disso.
- Essa equipe é declarada **vencedora**.
- O resultado final (placar por equipe, equipe vencedora e número de rodadas) é mostrado a todos os participantes.

### RN10: Validação das jogadas
- Em cada mão, cada participante joga exatamente uma carta; portanto, cada equipe joga uma carta por integrante.
- Um jogador só pode jogar cartas que estejam na sua mão.
- Um jogador não pode jogar fora da sua vez, nem jogar novamente se já participou da mão atual.
- Uma carta já jogada não volta a ser usada na mesma rodada.
- Com um pedido de truco esperando resposta, ninguém pode jogar carta.
- A carta encoberta só pode ser jogada a partir da 2ª mão (RN16).

### RN11: Reinício do jogo
- Ao fim da partida, o sistema oferece a opção de **começar uma nova partida**.
- Na nova partida, o placar volta a **0 x 0**, o primeiro distribuidor é sorteado de novo e o baralho é **reembaralhado**.
- As equipes e os jogadores podem manter os nomes ou informar novos.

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
| Uma equipe vence a 1ª e a 2ª | Essa equipe (a 3ª mão não é jogada) |
| Cada equipe vence uma das duas primeiras | Quem vencer a 3ª |
| 1ª vencida por A, 2ª empatada | **A** (quem venceu a 1ª) |
| 1ª empatada, 2ª vencida por B | **B** |
| 1ª e 2ª empatadas | Quem vencer a 3ª |
| 1ª vencida por A, 2ª por B, 3ª empatada | **A** (quem venceu a 1ª) |
| As três empatadas | **Ninguém pontua**, e uma nova rodada começa |

### RN14: Mão de onze
- Vale quando **só uma** das equipes tem **11 pontos**.
- Antes de qualquer jogada, o primeiro jogador dessa equipe na ordem da mão vê as próprias cartas e decide em nome da equipe:
  - **Jogar**: a rodada vale **3 pontos**.
  - **Correr**: a equipe adversária ganha **1 ponto** e a rodada termina.
- Na mão de onze **não se pode pedir truco**.

### RN15: Mão de ferro
- Vale quando **as duas equipes** têm **11 pontos**.
- As cartas são distribuídas **viradas para baixo**, e nenhum jogador vê as próprias cartas. Na vez de cada participante, ele escolhe uma posição (1ª, 2ª ou 3ª carta), e a carta só é revelada quando chega à mesa.
- A rodada vale **1 ponto**, e quem vencer ganha a partida.
- **Não se pode pedir truco** nem jogar carta encoberta.
- Se as três mãos empatarem, uma nova mão de ferro é disputada.

### RN16: Carta encoberta
- A partir da **2ª mão**, o jogador da vez pode jogar uma carta **virada para baixo**.
- A carta encoberta tem força **0**: perde para qualquer carta aberta e empata com outra encoberta.
- O valor da carta encoberta não é revelado a nenhum outro participante.

### RN17: Integridade e sigilo
- Só o sistema conhece a ordem do baralho.
- As cartas na mão de cada jogador só aparecem para o próprio dono, na vez dele; companheiros de equipe também não as veem.
- As cartas abertas na mesa, a vira, a manilha, o valor da rodada e o placar por equipe ficam visíveis para todos os participantes.

---

## 4. Requisitos funcionais

| ID | Requisito | Prioridade | RN |
|----|-----------|------------|----|
| RF01 | O sistema deve permitir escolher 1, 2 ou 3 jogadores por equipe e informar os nomes das duas equipes e de seus participantes. | Alta | RN01 |
| RF02 | O sistema deve permitir começar uma nova partida com placar 0 x 0. | Alta | RN09, RN11 |
| RF03 | O sistema deve sortear o primeiro distribuidor e passar a função ao próximo jogador da mesa a cada rodada. | Alta | RN04 |
| RF04 | O sistema deve montar o baralho de 40 cartas, sem 8, 9, 10 e curingas. | Alta | RN02 |
| RF05 | O sistema deve embaralhar o baralho de forma aleatória e uniforme antes de cada rodada. | Alta | RN03 |
| RF06 | O sistema deve distribuir 3 cartas para cada participante, seguindo a ordem da mesa, e virar a vira. | Alta | RN03 |
| RF07 | O sistema deve calcular e mostrar a manilha a partir da vira. | Alta | RN12 |
| RF08 | O sistema deve mostrar as cartas na mão apenas ao respectivo jogador, sem as revelar aos companheiros, e exibir uma tela de passagem de vez entre turnos. | Alta | RN03, RN17 |
| RF09 | O sistema deve controlar e indicar de quem é a vez. | Alta | RN04, RN10 |
| RF10 | O sistema deve permitir que o jogador da vez jogue uma carta aberta. | Alta | RN05 |
| RF11 | O sistema deve permitir jogar carta encoberta a partir da 2ª mão. | Média | RN16 |
| RF12 | O sistema deve validar cada jogada e recusar as inválidas com uma mensagem explicativa. | Alta | RN10 |
| RF13 | O sistema deve apurar o vencedor de cada mão pela força das cartas. | Alta | RN05, RN12 |
| RF14 | O sistema deve aplicar as regras de desempate para definir o vencedor da rodada. | Alta | RN13 |
| RF15 | O sistema deve permitir que o jogador da vez peça truco quando a regra permitir. | Alta | RN06 |
| RF16 | O sistema deve permitir que um jogador designado da equipe adversária aceite, recuse ou aumente o pedido (Seis, Nove, Doze) em nome da equipe. | Alta | RN06 |
| RF17 | O sistema deve controlar o nível da aposta e quem pode pedir o próximo nível. | Alta | RN06 |
| RF18 | O sistema deve encerrar a rodada e dar os pontos certos quando um pedido for recusado. | Alta | RN07, RN08 |
| RF19 | O sistema deve atualizar o placar ao fim de cada rodada. | Alta | RN07, RN08 |
| RF20 | O sistema deve mostrar o tempo todo o placar, a vira, a manilha, o valor da rodada, as cartas na mesa e o resultado das mãos já jogadas. | Alta | RN17 |
| RF21 | O sistema deve identificar a mão de onze e pedir a um jogador da equipe com 11 pontos a decisão de jogar ou correr em nome da equipe. | Alta | RN14 |
| RF22 | O sistema deve identificar a mão de ferro e conduzi-la com as cartas ocultas para todos os participantes. | Média | RN15 |
| RF23 | O sistema deve bloquear o pedido de truco na mão de onze e na mão de ferro. | Alta | RN06, RN14, RN15 |
| RF24 | O sistema deve detectar o fim da partida quando uma equipe chegar a 12 pontos. | Alta | RN09 |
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
| RNF08 | Extensibilidade | O modelo deve suportar partidas de 1x1, 2x2 e 3x3 jogadores, além de jogo em rede ou adversário controlado pelo computador. | Equipes e jogadores são entidades distintas, e as regras suportam de 1 a 3 participantes por equipe. |
| RNF09 | Portabilidade | O sistema deve rodar em Windows e Linux, ou em um navegador moderno (Chrome, Firefox ou Edge) se a versão for web. | Execução validada nas plataformas-alvo. |
| RNF10 | Disponibilidade | O jogo deve funcionar sem internet. | Partida completa jogada com a rede desligada. |
| RNF11 | Localização | Toda a interface e as mensagens devem estar em português do Brasil. | Nenhum texto em outro idioma visível ao usuário. |
| RNF12 | Recuperabilidade | Se o aplicativo fechar sem querer, a partida em andamento pode ser retomada (opcional). | Estado salvo ao fim de cada mão. |

---

## 6. Casos de uso

### 6.1 Atores

| Ator | Tipo | Descrição |
|------|------|-----------|
| **Jogador** | Primário (humano) | Participante de uma equipe. Em cada momento pode ser o **jogador da vez**, que joga carta ou pede truco, ou o **respondente**, que decide aceitar, correr ou aumentar em nome da equipe. |
| **Equipe** | Unidade competitiva (representada por seus jogadores) | Grupo de 1 a 3 jogadores que compartilha pontuação e disputa a partida contra a outra equipe. |
| **Sistema (Juiz)** | Interno | Embaralha, distribui, valida, apura e pontua. Aparece nos casos de uso incluídos (UC10 a UC12), que não são acionados diretamente pelo jogador. |

### 6.2 Lista de casos de uso

| ID | Caso de uso | Ator | Relações |
|----|-------------|------|----------|
| UC01 | Iniciar Partida | Jogador | «include» UC10 |
| UC02 | Jogar Carta | Jogador | «include» UC11 e UC12 |
| UC03 | Jogar Carta Encoberta | Jogador | «extend» UC02 |
| UC04 | Pedir Truco | Jogador | — |
| UC05 | Responder Truco | Jogador designado da equipe adversária | «include» UC12 (quando recusa) |
| UC06 | Aumentar Aposta | Jogador designado da equipe adversária | «extend» UC05 |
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
| **Pós-condições** | Partida criada com duas equipes de igual tamanho (1, 2 ou 3 jogadores cada), placar 0 x 0, primeiro distribuidor sorteado e primeira rodada distribuída. |
| **RN / RF** | RN01, RN02, RN03, RN04 / RF01–RF07 |

**Fluxo principal**
1. O jogador escolhe "Nova partida".
2. O sistema pede a quantidade de jogadores por equipe (1, 2 ou 3), os nomes das equipes e os nomes de seus participantes.
3. O jogador informa os dados e confirma.
4. O sistema valida os nomes (A1).
5. O sistema cria a partida com placar 0 x 0.
6. O sistema sorteia o primeiro distribuidor.
7. O sistema executa **UC10: Distribuir Cartas**.
8. O sistema mostra a tela de passagem de vez para o jogador "mão" e o caso de uso termina.

**Fluxos alternativos**
- **A1. Dados inválidos:** se alguma equipe não tiver de 1 a 3 participantes, as quantidades forem diferentes, algum nome estiver vazio ou houver nomes duplicados, o sistema mostra uma mensagem e volta ao passo 2.
- **A2. Cancelar:** se o jogador cancelar no passo 3, o sistema volta ao menu principal.

---

#### UC02: Jogar Carta
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador da vez |
| **Objetivo** | Baixar uma carta na mesa na mão atual. |
| **Pré-condições** | Rodada em andamento, sem pedido de truco esperando resposta, e é a vez do jogador. |
| **Pós-condições** | A carta sai da mão do jogador e vai para a mesa. A vez passa ao próximo participante da outra equipe, ou a mão é apurada após todos jogarem. |
| **RN / RF** | RN05, RN10, RN12, RN13 / RF09–RF14 |

**Fluxo principal**
1. O sistema mostra as cartas do jogador da vez, a vira, a manilha e as cartas já na mesa.
2. O jogador escolhe uma carta.
3. O sistema valida a jogada (E1).
4. O sistema tira a carta da mão do jogador e coloca na mesa.
5. Se ainda houver participantes que não jogaram nesta mão, o sistema passa a vez ao próximo e mostra a tela de passagem de vez (A1).
6. Se todos já jogaram, o sistema executa **UC11: Apurar Mão**.
7. O sistema verifica se a rodada já tem vencedor (RN13). Se tiver, executa **UC12: Encerrar Rodada e Pontuar** (A2).
8. O sistema começa a próxima mão, dando a vez ao vencedor da mão anterior ou, em caso de empate, a quem abriu a mão empatada.

**Fluxos alternativos**
- **A1. Mão incompleta:** o sistema só passa a vez ao próximo participante, sem apurar nada.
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
| **Pré-condições** | Rodada normal (não é mão de onze nem de ferro), é a vez do jogador, ele ainda não jogou nesta mão, não há pedido esperando resposta, o valor atual é menor que 12 e a equipe do jogador não foi a última a aceitar um pedido. |
| **Pós-condições** | Pedido registrado e esperando a resposta do jogador designado da equipe adversária. |
| **RN / RF** | RN06 / RF15, RF17, RF23 |

**Fluxo principal**
1. O jogador escolhe "Truco!". O rótulo do botão muda conforme o nível seguinte: Truco, Seis, Nove ou Doze.
2. O sistema verifica se o pedido é permitido (E1).
3. O sistema registra o pedido do próximo nível e pausa o jogo.
4. O sistema mostra a tela de passagem de vez ao adversário com o pedido de resposta.
5. O fluxo segue para **UC05: Responder Truco**.

**Fluxos de exceção**
- **E1. Pedido não permitido:** o botão fica desabilitado. Se mesmo assim for acionado, o sistema mostra o motivo (por exemplo, "Sua equipe não pode aumentar a própria aposta" ou "Truco proibido na mão de onze").

---

#### UC05: Responder Truco
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador designado da equipe adversária (quem recebeu o pedido) |
| **Objetivo** | Aceitar, recusar ou aumentar o pedido de aposta. |
| **Pré-condições** | Existe um pedido de truco esperando resposta. |
| **Pós-condições** | Aposta aceita (o valor da rodada muda), aposta aumentada (o pedido volta à equipe que pediu antes) ou rodada encerrada por recusa. |
| **RN / RF** | RN06, RN07 / RF16–RF18 |

**Fluxo principal (aceitar)**
1. O sistema mostra ao respondente o pedido ("A equipe adversária pediu TRUCO, valendo 3") e apenas as cartas dele.
2. O jogador designado escolhe "Aceitar" em nome da equipe.
3. O sistema muda o valor da rodada para o nível pedido e registra quem fez o pedido.
4. O sistema devolve a vez a quem estava jogando antes do pedido, que continua no passo 2 do UC02.

**Fluxos alternativos**
- **A1. Recusar (correr):** no passo 2, o jogador designado escolhe "Correr". O sistema dá à equipe que pediu o valor vigente antes do pedido (RN07) e executa **UC12**.
- **A2. Aumentar:** no passo 2, o jogador designado escolhe "Seis", "Nove" ou "Doze", o que dispara **UC06**.

---

#### UC06: Aumentar Aposta *(estende UC05)*
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador designado da equipe adversária |
| **Pré-condições** | O nível pedido é menor que Doze. |
| **Pós-condições** | Novo pedido registrado, agora esperando resposta do jogador designado da outra equipe. |
| **RN / RF** | RN06 / RF16, RF17 |

**Fluxo principal**
1. O adversário escolhe aumentar.
2. O sistema registra que o nível anterior foi aceito de forma implícita e que um novo pedido foi feito no nível seguinte.
3. As equipes alternam os papéis: o jogador designado da equipe que pediu antes agora responde.
4. O fluxo volta ao UC05 com os papéis trocados.

**Regra de exceção**
- Se o nível pedido já for **Doze**, a opção de aumentar não aparece.

---

#### UC07: Decidir Mão de Onze
| Campo | Descrição |
|-------|-----------|
| **Ator** | Jogador designado da equipe com 11 pontos |
| **Pré-condições** | Só uma equipe tem 11 pontos e as cartas já foram distribuídas. |
| **Pós-condições** | A rodada segue valendo 3 pontos, sem truco, ou termina com 1 ponto para a equipe adversária. |
| **RN / RF** | RN14 / RF21, RF23 |

**Fluxo principal**
1. O sistema mostra ao jogador designado as próprias cartas e a vira, com a pergunta "Mão de onze: jogar ou correr?".
2. O jogador escolhe "Jogar" em nome da equipe.
3. O sistema define o valor da rodada como 3 e bloqueia o truco.
4. A rodada começa normalmente (UC02).

**Fluxos alternativos**
- **A1. Correr:** no passo 2, o jogador escolhe "Correr". O sistema dá 1 ponto à equipe adversária e executa **UC12**.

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
| **Pré-condições** | A partida anterior terminou (uma equipe chegou a 12 pontos). |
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
2. O sistema dá 3 cartas para cada participante, em ordem de jogo, começando pelo jogador "mão".
3. O sistema vira a próxima carta (a vira) e calcula a manilha (RN12).
4. O sistema verifica a pontuação:
   - se só uma equipe tem 11 pontos, segue para **UC07**;
   - se as duas equipes têm 11 pontos, marca a rodada como mão de ferro (RN15);
   - nos outros casos, a rodada vale 1 ponto.
5. O sistema define o jogador "mão" como o primeiro a jogar.

#### UC11: Apurar Mão *(incluído)*
**Fluxo principal**
1. O sistema calcula a força de cada carta jogada (RN12 e RN16).
2. O sistema compara a carta mais forte de cada equipe. A equipe com maior força vence; se as maiores forças forem iguais, a mão fica empatada.
3. O sistema registra a equipe vencedora (ou empate) e mostra o resultado a todos os participantes.

#### UC12: Encerrar Rodada e Pontuar *(incluído)*
**Fluxo principal**
1. O sistema identifica a equipe vencedora e os pontos, seja pelas mãos (RN13), por recusa (RN07) ou pela decisão na mão de onze (RN14).
2. O sistema soma os pontos à equipe vencedora, com limite de 12.
3. O sistema grava a rodada no histórico.
4. Se uma equipe chegou a 12 pontos, encerra a partida e segue para **UC09**, passo 1.
5. Se não, troca o distribuidor e executa **UC10**.

---

## 7. Diagrama de casos de uso

### 7.1 Versão em Mermaid

```mermaid
flowchart LR
    J(("🧑 Jogador"))

    subgraph SIS["Sistema: Truco Paulista (duas equipes, 1 a 3 jogadores por equipe)"]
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

rectangle "Sistema: Truco Paulista (duas equipes, 1 a 3 jogadores por equipe)" {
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

    J->>UI: Nova partida (equipes e participantes)
    UI->>C: iniciarPartida(equipes, jogadores)
    alt configuração ou nomes inválidos
        C-->>UI: ErroValidacao
        UI-->>J: Exibe mensagem de erro
    else nomes válidos
        C->>P: new Partida(equipeA, equipeB, jogadores)
        P->>PL: zerar()
        P->>P: sortearDistribuidor()
        C->>P: iniciarNovaRodada()
        P->>B: montar()
        P->>B: embaralhar()
        P->>R: new Rodada(numero, distribuidor, tipo)
        P->>R: iniciar(baralho)
        loop 3 passadas de distribuição
            loop cada participante, em ordem de jogo
                R->>B: distribuir(1)
                B-->>R: carta
            end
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
        else todos os participantes jogaram
            R->>M: apurar(manilha)
            M-->>R: vencedor ou empate
            R->>R: verificarVencedorRodada()
            alt rodada definida
                R-->>C: ResultadoRodada(vencedor, pontos)
                C->>P: finalizarRodada(resultado)
                P->>PL: adicionarPontos(equipeVencedora, pontos)
                P->>P: verificarFimDePartida()
                alt alguém chegou a 12
                    P-->>C: partida finalizada
                    C-->>UI: ResultadoFinal
                    UI-->>J: Tela da equipe vencedora (ver SD05)
                else partida continua
                    P->>P: avancarDistribuidor()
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
    actor J2 as Respondente da equipe adversária
    participant UI as InterfaceJogo
    participant C as ControladorPartida
    participant R as Rodada
    participant A as Aposta
    participant P as Partida

    J1->>UI: Clica em "Truco!" em nome da equipe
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
            UI-->>J1: "A equipe adversária pediu SEIS!"
            Note over J1,J2: A resposta seguinte cabe ao próximo jogador designado da outra equipe
        end
    end
```

### SD04: Mão de onze (UC07)

```mermaid
sequenceDiagram
    autonumber
    actor J as Jogador designado da equipe com 11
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
        R-->>C: ResultadoRodada(equipeAdversaria, 1)
        C->>P: finalizarRodada(resultado)
        P->>PL: adicionarPontos(equipeAdversaria, 1)
        P->>P: avancarDistribuidor() e iniciarNovaRodada()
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
    INI([Início]) --> NOMES[/Escolher 1, 2 ou 3 jogadores<br/>e informar equipes e nomes/]
    NOMES --> VAL{Equipes equilibradas<br/>e nomes válidos?}
    VAL -- Não --> NOMES
    VAL -- Sim --> ZERA[Placar 0 x 0<br/>Sortear distribuidor]
    ZERA --> DIST[Embaralhar e distribuir 3 cartas<br/>Virar a vira e calcular a manilha]
    DIST --> TIPO{Pontuação atual?}
    TIPO -- "Só uma equipe com 11" --> ONZE[[Fluxo Mão de Onze, FL05]]
    TIPO -- "As duas equipes com 11" --> FERRO[Mão de ferro<br/>cartas ocultas, vale 1]
    TIPO -- "Outros casos" --> NORMAL[Rodada normal<br/>vale 1]
    ONZE --> JOGAR
    FERRO --> JOGAR
    NORMAL --> JOGAR[[Disputar rodada, FL02]]
    JOGAR --> PONTUA[Somar pontos ao vencedor da rodada]
    PONTUA --> FIM12{Alguma equipe chegou a 12?}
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
    A([Início da rodada]) --> B[Mão 1<br/>abre o jogador seguinte ao distribuidor]
    B --> C[Passagem de vez<br/>mostra as cartas do jogador da vez]
    C --> D{Ação do jogador}
    D -- "Pedir truco" --> T[[Fluxo do truco, FL04]]
    T --> TR{Resultado do truco}
    TR -- "Aceito" --> D
    TR -- "Recusado" --> FIMR([Rodada encerrada<br/>pontos para a equipe que pediu])
    D -- "Jogar carta" --> E{Jogada válida?<br/>RN10}
    E -- Não --> ERR[/Mostrar motivo/] --> D
    E -- Sim --> F[Carta vai para a mesa]
    F --> G{Todos os participantes<br/>já jogaram nesta mão?}
    G -- Não --> H[Passar a vez ao próximo participante] --> C
    G -- Sim --> I[Comparar forças<br/>manilha, naipe, encoberta]
    I --> J{Resultado da mão}
    J -- "Vitória de uma equipe" --> K[Registrar equipe vencedora]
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
    A([Jogador da vez pede Truco pela equipe]) --> B{Pedido permitido?}
    B -- "Não: mão de onze ou ferro,<br/>valor 12, aposta dele mesmo<br/>ou já jogou na mão" --> BX[/Ação bloqueada/] --> Z([Volta à jogada])
    B -- Sim --> C[Proposta = próximo nível<br/>3, 6, 9 ou 12]
    C --> D[Jogo pausado<br/>passagem ao respondente da outra equipe]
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
    A([Cartas distribuídas]) --> B{Quantas equipes têm 11?}
    B -- Nenhum --> N([Rodada normal])
    B -- Uma equipe --> C[Mostrar cartas e vira<br/>ao jogador designado com 11]
    C --> D{Jogar ou correr?}
    D -- Jogar --> E[Rodada vale 3<br/>truco bloqueado] --> R([Disputar rodada, FL02])
    D -- Correr --> F[Equipe adversária ganha 1 ponto] --> X([Rodada encerrada])
    B -- Duas equipes --> G[Mão de ferro<br/>cartas viradas para baixo para todos]
    G --> H[Vale 1 ponto<br/>truco e encoberta bloqueados]
    H --> I[Cada participante escolhe a posição<br/>na própria vez; a carta é revelada na mesa]
    I --> J{Rodada definida?}
    J -- "Sim" --> W([Vencedor chega a 12 e vence a partida])
    J -- "Empate total" --> G
```

### FL06: Estados da rodada

```mermaid
stateDiagram-v2
    [*] --> Distribuindo
    Distribuindo --> AguardandoDecisaoOnze: só uma equipe com 11
    Distribuindo --> EmAndamento: rodada normal ou mão de ferro
    AguardandoDecisaoOnze --> EmAndamento: jogar (vale 3)
    AguardandoDecisaoOnze --> Finalizada: correr (+1 equipe adversária)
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
        +iniciarPartida(String nomeEquipeA, List~String~ equipeA, String nomeEquipeB, List~String~ equipeB) void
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
        -List~Equipe~ equipes
        -Jogador distribuidor
        -LocalDateTime dataInicio
        +iniciar() void
        +sortearDistribuidor() void
        +avancarDistribuidor() void
        +iniciarNovaRodada() Rodada
        +finalizarRodada(ResultadoRodada r) void
        +verificarFimDePartida() boolean
        +obterVencedor() Equipe
        +reiniciar() void
    }

    class Jogador {
        -int id
        -String nome
        -Equipe equipe
        -List~Carta~ cartasNaMao
        +receberCarta(Carta c) void
        +possuiCarta(Carta c) boolean
        +removerCarta(Carta c) Carta
        +limparMao() void
    }

    class Equipe {
        -int id
        -String nome
        -List~Jogador~ jogadores
        +adicionarJogador(Jogador j) void
        +participantes() List~Jogador~
    }

    class Placar {
        -Map~Equipe, int~ pontos
        +adicionarPontos(Equipe e, int pts) void
        +pontosDe(Equipe e) int
        +alguemVenceu(int alvo) boolean
        +obterVencedora(int alvo) Equipe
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
        -List~Jogador~ ordemDeJogo
        -Jogador jogadorDaVez
        -Jogador jogadorMao
        -Equipe equipeVencedora
        +iniciar(Baralho b) void
        +definirTipo(Placar p) void
        +registrarJogada(Jogador j, Carta c, boolean enc) void
        +maoAtual() Mao
        +novaMao(Jogador iniciante) void
        +passarVez() void
        +verificarVencedorRodada() ResultadoRodada
        +podePedirTruco(Jogador j) boolean
        +encerrarPorRecusa(Equipe e, int pts) ResultadoRodada
        +aceitarMaoDeOnze() void
        +recusarMaoDeOnze() ResultadoRodada
        +valorEmJogo() int
    }

    class Mao {
        -int numero
        -Jogador iniciante
        -Jogador jogadorDaCartaMaisForte
        -Equipe equipeVencedora
        -boolean empatada
        +adicionarJogada(Jogada j) void
        +estaCompleta() boolean
        +apurar(Valor manilha) Equipe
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
        -Equipe equipeSolicitante
        -Equipe ultimaEquipeProponenteAceita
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
        -Equipe equipeVencedora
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
    Partida "1" o-- "2" Equipe : equipes
    Equipe "1" o-- "1..3" Jogador : participantes
    Partida "1" *-- "1" Placar
    Partida "1" *-- "1" Baralho
    Partida "1" *-- "1..*" Rodada : histórico
    Baralho "1" o-- "40" Carta
    Rodada "1" *-- "1..3" Mao
    Rodada "1" *-- "1" Aposta
    Rodada --> "1" Carta : vira
    Rodada ..> ResultadoRodada : gera
    Mao "1" *-- "0..6" Jogada
    Jogada --> "1" Jogador
    Jogada --> "1" Carta
    Jogador "1" o-- "0..3" Carta : cartasNaMao
    Jogador --> "1" Equipe : pertence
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

    EQUIPE {
        int id PK
        int partida_id FK
        varchar nome
        int pontos_finais
    }

    PARTIDA {
        int id PK
        datetime data_inicio
        datetime data_fim
        varchar estado "AGUARDANDO_INICIO | EM_ANDAMENTO | FINALIZADA"
        int equipe_vencedora_id FK
        int pontos_vitoria "padrão 12"
    }

    PARTICIPACAO {
        int partida_id PK, FK
        int jogador_id PK, FK
        int equipe_id FK
        int posicao "posição do jogador na ordem da mesa"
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
        int equipe_vencedora_id FK "nulo se empate total"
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
        int equipe_vencedora_id FK "nulo se empate"
        boolean empatada
    }

    JOGADA {
        int id PK
        int mao_id FK
        int jogador_id FK
        int carta_id FK
        boolean encoberta
        int ordem "1 a 6"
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
    PARTIDA ||--|{ PARTICIPACAO : "tem 2 a 6 jogadores"
    PARTIDA ||--|{ EQUIPE : "tem exatamente 2 equipes"
    EQUIPE ||--|{ PARTICIPACAO : "tem 1 a 3 jogadores"
    PARTIDA ||--|{ RODADA : contém
    JOGADOR ||--o{ RODADA : distribui
    CARTA ||--o{ RODADA : "é vira de"
    RODADA ||--|{ CARTA_DISTRIBUIDA : distribui
    JOGADOR ||--o{ CARTA_DISTRIBUIDA : recebe
    CARTA ||--o{ CARTA_DISTRIBUIDA : "é distribuída"
    RODADA ||--o{ MAO : "tem até 3"
    MAO ||--o{ JOGADA : "tem até 6"
    JOGADOR ||--o{ JOGADA : realiza
    CARTA ||--o{ JOGADA : "é jogada"
    RODADA ||--o{ EVENTO_APOSTA : registra
    JOGADOR ||--o{ EVENTO_APOSTA : executa
```

### 11.1 Restrições de integridade

| Restrição | Descrição |
|-----------|-----------|
| RI01 | `PARTIDA` tem exatamente 2 equipes; cada equipe tem de 1 a 3 jogadores e as duas equipes têm o mesmo número de participantes. |
| RI02 | `CARTA_DISTRIBUIDA` tem exatamente 3 cartas por jogador em cada rodada, e uma carta não se repete na mesma rodada nem é igual à vira. |
| RI03 | Cada `JOGADA.carta_id` precisa estar em `CARTA_DISTRIBUIDA` para o mesmo jogador e a mesma rodada (RN10). |
| RI04 | `MAO.numero` vai de 1 a 3 e é único dentro da rodada; cada jogador pode ter no máximo uma `JOGADA` por mão. |
| RI05 | `JOGADA.encoberta = true` só é aceita quando `MAO.numero >= 2` e `RODADA.tipo <> 'MAO_DE_FERRO'`. |
| RI06 | `EVENTO_APOSTA` não existe para rodadas do tipo `MAO_DE_ONZE` ou `MAO_DE_FERRO`. |
| RI07 | A soma de `valor_final` das rodadas vencidas por uma equipe, com limite de 12, é igual a `EQUIPE.pontos_finais`. |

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
