We use the MOSCOW technique as we find it very easy and comprehensive, because this technique allows us to classify our requirements in a simple way by thinking carefully about what is needed in a project when defining it. In addition, this technique covers a wide range of concepts using initials which will help us at the time of the agreement of requirements. 

# Moscow Technique
Tecnica Moscouw | US | # Sprint
-- | -- | --
M | US-01. Aprender a usar el motor grafico | 1
M | US-02. Elegir el nombre del juego | 1
M | US-03. Seleccionar los sprites para los personajes | 1
S | US-04. Crear el primer escenario | 1
M | US-05. Crear las colisiones | 2
M | US-06. Crear las hitbox | 2
S | US-07. Crear el combo basico del primer personaje | 2
S | US-08. Sonidos de personajes | 3
C | US-09. Musica | 3
S | US-10. Buscar los sprites para los escenarios de batalla | 1
C | US-11. Buscar sprites de las particulas (polvo, golpes, sangre, estela de movimiento) | 2
C | US-12. Crear contador para la pelea | 3
M | US-13. Crear las animacion de personaje estatico | 1
M | US-14. Crear las animacion de personaje en movimiento | 1
S | US-15. Crear las animacion de salto del personaje | 1
M | US-16. Crear barras de vida personaje | 2
M | US-17. Matematica de los golpes recibidos | 3
W | US-18. Crear ultis de los personajes | 3
M | US-19. Crear Combos especiales de los personajes | 2
M | US-20. Crear barra de carga para el combo especial | 3

# Product Vision Board
![image](https://github.com/user-attachments/assets/9af5157e-247a-4846-b143-0bff8033e8cd)
<h3>--Description<h3>
<body>ola <body>

# Domain Model

![image](https://github.com/user-attachments/assets/cead4508-d675-4225-9849-50b164fe591a)
<h3>--Description<h3>
<body>ola <body>

# High-Level Diagram
![image](https://github.com/user-attachments/assets/a1c57269-3d6a-47cf-9f9e-1eb98a96e0ba)
<h3>--Description<h3>
<body>
This diagram shows how a 2D fighting game works, like in MUGEN. Here’s a simple explanation:

Player: A person who plays the game by controlling a character.

Character: The fighter the player controls. Each character has a name, health, special moves, animations, and effects (like fire or smoke).

Battle Stage: The arena where the fight happens. It has a timer, invisible barriers (colliders), an optional hidden surprise (Easter egg), and a background.

MUGEN: The game engine that holds all the characters and battle stages, as well as different game modes.

The diagram shows that:

A player controls one or more characters.
Two characters fight on one stage.
MUGEN stores many characters and stages. <body>