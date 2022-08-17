# About

## What is OSRS Bot COLOR?

OSRS Bot COLOR is a desktop application that allows you to organize, control, and monitor color bots for Old School Runescape and private server variants. Additionally, it is designed in such a way that helps inexperienced programmers create their own bots using our custom libraries.

## What is a color bot?

A color bot is one of the simplest ways to implement automation in Old School Runescape. They've been around since Runescape's debut and are still popular today. They typically function based on static pixel coordinates and their color values. Changes in pixel colors can prompt the bot to perform certain actions.

### Pros:

- They're easy to create. Even novice programmers will find that the creation of color-based scripts is intuitive.
- They can be hard to detect when coded well. Color bots do not interact with the Runescape/Runelite client's code, so they cannot be affected by [counter-injection](https://runescape.wiki/w/ClusterFlutterer) methods .

### Cons:

- Color bots are prone to strange behaviour. Without careful design, they can lose their way and look very suspicious to nearby players.
- They do not have access to the game's code (or Runelite's API), meaning they don't have access to the most accurate details of the game's state (E.g., exact location of NPCs, nearby players, items matching IDs, etc.). This makes extracting game information *challenging*, but OSRS-Bot-COLOR is designed to simplify those tasks using computer vision (E.g., image recognition, optical character recognition, OpenCV, etc.).

For more, see the [OSRS Wiki](https://oldschool.runescape.wiki/w/Botting#Colour_bots).