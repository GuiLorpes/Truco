# Requisitos funcionais

| ID | Requisito | Prioridade | RN |
|----|-----------|------------|----|
| RF01 | O sistema deve permitir informar o nome dos 4 jogadores antes de começar a partida. | Alta | RN01 |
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
| RF21 | O sistema deve identificar a mão de onze e pedir a decisão de jogar ou correr ao time com 11 pontos. | Alta | RN14 |
| RF22 | O sistema deve identificar a mão de ferro e conduzi-la com as cartas ocultas para todos os jogadores. | Média | RN15 |
| RF23 | O sistema deve bloquear o pedido de truco na mão de onze e na mão de ferro. | Alta | RN06, RN14, RN15 |
| RF24 | O sistema deve detectar o fim da partida quando um time chegar a 12 pontos. | Alta | RN09 |
| RF25 | O sistema deve mostrar o resultado final da partida. | Alta | RN09 |
| RF26 | O sistema deve oferecer a opção de nova partida ao fim do jogo. | Média | RN11 |
| RF27 | O sistema deve registrar o histórico das rodadas (vira, jogadas, apostas, vencedor e pontos) para consulta durante a partida. | Baixa | RN08 |
| RF28 | O sistema deve permitir consultar as regras do jogo durante a partida. | Baixa | — |

---

# Requisitos não funcionais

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
| RNF08 | Extensibilidade | O modelo deve permitir incluir depois o modo de 2 jogadores (duelo) e 6 jogadores (trios), jogo em rede ou adversário controlado pelo computador sem reescrever as regras. | Jogadores representados por uma abstração, e regras que não dependem do número fixo de 4. |
| RNF09 | Portabilidade | O sistema deve rodar em Windows e Linux, ou em um navegador moderno (Chrome, Firefox ou Edge) se a versão for web. | Execução validada nas plataformas-alvo. |
| RNF10 | Disponibilidade | O jogo deve funcionar sem internet. | Partida completa jogada com a rede desligada. |
| RNF11 | Localização | Toda a interface e as mensagens devem estar em português do Brasil. | Nenhum texto em outro idioma visível ao usuário. |
| RNF12 | Recuperabilidade | Se o aplicativo fechar sem querer, a partida em andamento pode ser retomada (opcional). | Estado salvo ao fim de cada mão. |
