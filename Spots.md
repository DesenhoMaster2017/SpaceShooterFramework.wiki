# Frozen Spots

GameController
* Gerencia as cenas do jogo

GameWorld
* Gerencia eventos do jogo, colisão, reciclagem

GameEvolver
* Gerencia eventos


# Hot Spots

Hot spots são partes do código que comunicam as funções internas da framework com aplicações externas. 

Scenes (Herança e implementação)
* Ranking, menus, etc
A framework possui um gerenciamento de cenas para organizar o andamento do jogo. As cenas são gerenciadas pela GameController. A GameScene, classe abstrata, é passível de herança e implementação.

Behavior
* Movimentação dos inimigos

Events (Composição + Interface)
* Eventos do jogo
A framework possui um gerenciamento de eventos do jogo, podem ser adicionados novos eventos dinamicamente. Mas a implementação do gerenciamento de eventos é encapsulada. É aberto uma interface para callback do disparo dos evento.

Banco de dados 
* Persistência dos dados do jogo
não implementado.

Game Entity (Herança)
* Entidade básica do jogo


Player (Herança)
* Entidade que lida com inputs

Observer-HUD 
* Mostra as informações do jogo pro jogador

Pool (Herança e implementação)
* Gerência reciclagem dos objetos
