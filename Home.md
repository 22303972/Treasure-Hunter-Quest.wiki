# Treasure hunter quest : 2D game development 
##  Student id: 223039721
### COM4008 Programming concepts
 1. Introduction: This reports describes treasure hunter quest 2D game development. I built this game by using python programming language and the pygame library, which provides tools.
2. Game title: Treasure hunter quest
 Stroyline: In my game, i play as a Elara voss, an adventurous explorer. In game players, navigates a maze- like level to collect three treasures, avoid enemies, reach an exit door within a 5-minute time limit. The game features health management, item collection (potions and keys), and a high-score system. The objective is to collect all treasures and exit the level while maintaining health, which gradually drains over time and upon enemy contact.
3. Bullet points, features and requirement: The treasure hunter quest game was carefully created to not only meet but also go beyond the basic requirements from the assignment instructions. The game includes basic features like a single level, a character with changing attributes, collectible items, and challenging obstacles.
2D game with one level: The game is entirely two-dimensional. The graphics are created using Pygame's basic shape like surfaces and rectangles.
Playable character Attributes: The main attribute for the explorer character is health, which starts at 100 points to represent full energy. This health goes down when the character faces dangers: it loses 10 points each time an enemy hits it which acts like physical damage, and it also loses 1  point every 10 seconds.
Key collection and usage: Keys are picked up automatically when the player character touches them. Once collected, an item is added to a list that acts as the inventory in the player class and is removed from the game world to prevent the players from collecting it again. The inventory can hold many different types of items including potions, keys, and treasures.  Each type of item is used in its own way: for example, potions are used by pressing the P key.
4. Design consideration: planning was done before any coding started. This was to make sure the treasure hunter quest game had a strong foundation and to avoid problems like messy, code or slow performance.The focus was on modularity, meaning the code is split into separate independent sections.
Encapsulation: This meaning keeping internal data hidden.
Polymorphism: This allows different objects to use the same method names .
CLASS DIAGRAM BREAKDOWN 