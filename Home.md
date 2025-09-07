# Treasure hunter quest : 2D game development 
##  Student id: 223039721
### COM4008 Programming concepts
 1. Introduction: This reports describes treasure hunter quest 2D game development. I built this game by using python programming language and the pygame library, which provides tools.
2. Game title: Treasure hunter quest
 Stroyline: In my game, i play as a Elara voss, an adventurous explorer. In game players, navigates a maze- like level to collect three treasures, avoid enemies, reach an exit door within a 5-minute time limit. The game features health management, item collection (potions and keys), and a high-score system. The objective is to collect all treasures and exit the level while maintaining health, which gradually drains over time and upon enemy contact.
3. Bullet points, features and requirement: The treasure hunter quest game was carefully created to not only meet but also go beyond the basic requirements from the assignment instructions. The game includes basic features like a single level, a character with changing attributes, collectible items, and challenging obstacles.
2D game with one level: The game is entirely two-dimensional. The graphics are created using Pygame's basic shape like surfaces and rectangles.
Playable character Attributes: The main attribute for the explorer character is health, which starts at 100 points to represent full energy. This health goes down when the character faces dangers: it loses 10 points each time an enemy hits it which acts like physical damage, and it also loses 1  point every 10 seconds.
Key collection and usage: Keys are picked up automatically when the player character touches them. Once collected, an item is added to a list that acts as the 