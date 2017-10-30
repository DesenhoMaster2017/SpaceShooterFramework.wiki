# Frozen Spots
A parte da framework que não foi projetada para adaptação definido a arquitetura geral de um sistema e seus componentes básicos.

GameController
* Responsável por controlar a transição das cenas do jogo.

GameWorld
* Responsável por analizar as colisões que ocorrem na cena e gerenciar as pools de Game Entities.

GameEvolver
* Controla os eventos que ocorrem com a progreção do jogo.


# Hot Spots

Scenes
* Ranking, menus, etc

Behavior
* Movimentação dos inimigos

Events
* Eventos do jogo

Banco de dados
* Persistência dos dados do jogo

Game Entity
* Entidade 

Player
* Entidade que lida com inputs

Observer-HUD
* Mostra as informações do jogo pro jogador

Pool
* Gerência reciclagem dos objetos
