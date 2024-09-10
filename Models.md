We use the MOSCOW technique as we find it very easy and comprehensive, because this technique allows us to classify our requirements in a simple way by thinking carefully about what is needed in a project when defining it. In addition, this technique covers a wide range of concepts using initials which will help us at the time of the agreement of requirements. 

# Moscow Technique
 Moscow Technique | US | # Sprint
-- | -- | --
M | US-01. Learn M.U.G.E.N | 1
M | US-02. Choose the game's name | 1
M | US-03. Look for character sprites | 1
S | US-04. Create first battle stage| 1
M | US-05. Create collisions | 2
M | US-06. Create hitbox | 2
S | US-07. Create the basic combo | 2
S | US-08. Character sounds | 3
C | US-09. Music | 3
S | US-10. Look for battle stages sprites | 1
C | US-11. Look for effects sprites (dust, punch, blood, aura) | 2
C | US-12. Create timer for battle | 3
M | US-13. Create stand animation | 1
M | US-14. Create the movement for character | 1
S | US-15. Create jump animation | 1
M | US-16. Create health point bar  | 2
M | US-17. Create consecutive combos | 3
W | US-18. Create specials attack | 3
M | US-19. Create specials combos| 2
M | US-20. Create the power charge bar | 3

# Product Vision Board
![image](https://github.com/user-attachments/assets/9af5157e-247a-4846-b143-0bff8033e8cd)


# Domain Model
![image](https://github.com/user-attachments/assets/ffecc5ec-5906-483e-b68c-8dcb08b78b54)

<h2>- Description<h2>

This diagram shows how a 2D fighting game works, like in MUGEN. Here’s a simple explanation:


* Player: A person who plays the game by controlling a character.

* Character: The fighter the player controls. Each character has a name, health, special moves, animations, and effects (like fire or smoke).

* Battle Stage: The arena where the fight happens. It has a timer, invisible barriers (colliders), an optional hidden surprise (Easter egg), and a background.

* MUGEN: The game engine that holds all the characters and battle stages, as well as different game modes.

# High-Level Diagram
![image](https://github.com/user-attachments/assets/33fce261-1c37-4ff0-91aa-8883b480e2d0)
<h2>- Description <h2>

This diagram outlines the game development flow:

* User Interface: Manages menus and visual effects for player interaction.
* Game Program: Handles core mechanics like combat, intros, special moves, outros, and battle stages.
* Game Engine: Processes sound, animations, and screen transitions.
* User Experience: Delivers the final gameplay and sound on the PC platform.

# Deployment Diagram
![image](https://github.com/user-attachments/assets/f539e370-5663-42f6-8951-2d126b8db24d)


# Relational Data Base Model
![image](https://github.com/user-attachments/assets/c45e4695-f123-42be-8ea7-f3f7975f675c)
<h2>-Description<h2>

In MUGEN, there is no traditional database model like the one you would find in a relational database management system (SQL) or NoSQL. Instead of a structured database, MUGEN works with independent files organized into folders, where each game component (characters, stages, sounds, etc.) is stored in text and multimedia files.

<h3>-- Characters<h3>

Characters in MUGEN are stored as individual files and folders. Each character has its own folder within the chars directory, which includes:

* .def files: Define the character's properties, such as their name, animations, and stats.

* .sff files: Contain the character’s images (sprites).

* .air files: Store the animations of the character’s movements.

* .cmd files: Define control commands and special moves.

* .cns files: Configure the character's physical properties, like speed, strength, gravity, etc.

* .snd files: Store sound effects and the character’s voice.

<h3>--- Stages<h3>

Stages in MUGEN are saved in the stages folder with a .def file format, which defines the appearance, background, and dimensions of the stage. These files also reference external images (in .sff or .png format) for background sprites and special effects

<h3>--- Sound<h3>

Sound effects and background music for characters and stages are stored in sound files like .wav or .mp3, which are referenced within the corresponding .def files.

# Component Diagram
![image](https://github.com/user-attachments/assets/bd1f1f38-4d3c-4548-a20c-7035181bc20f)
<h2>- Description<h2>

This diagram represents the flow of interactions in a MUGEN game system:

Player: Interacts with the game through the interface.
M.U.G.E.N: The core game engine that connects everything:
* Game Mode: Determines the type of gameplay.
* Characters: Holds the character data, which includes individual statistics.
Battle Stages: The fighting arenas, each with a timer and linked stages.
The player uses MUGEN to select characters and battle stages, and the game mode controls how the match is played. The engine processes character stats and stage conditions to deliver the gameplay experience.

#Mockup
![image](https://github.com/user-attachments/assets/05c889ca-bb71-461d-9cae-9afad471abc9)
![image](https://github.com/user-attachments/assets/0b470d4c-4087-4e3c-968c-ced5584d3eee)
![image](https://github.com/user-attachments/assets/65f69992-bea4-4b34-8969-46b9151074ba)
![image](https://github.com/user-attachments/assets/99801b19-b13c-4d2e-855b-cf441140a16c)


