*Updated to v0.3.1-alpha*

# Getting Started

## Prerequisites
This tutorial will walk you through the basics of creating your first OSBC bot. It is helpful to understand the basics of object-oriented programming ([variables](https://www.w3schools.com/python/python_variables.asp), [for loops](https://www.w3schools.com/python/python_for_loops.asp), [while loops](https://www.w3schools.com/python/python_while_loops.asp), [functions](https://www.w3schools.com/python/python_functions.asp) and [classes](https://www.w3schools.com/python/python_classes.asp)). Before beginning, consider reading the [Design](https://github.com/kelltom/OSRS-Bot-COLOR/wiki/Design) document to better understand the architecture of OSBC. Please see the [Developer Setup](https://github.com/kelltom/OSRS-Bot-COLOR/wiki/Developer-Setup) page for instructions on how to set up your development environment.

## Safety
It's important to understand that Jagex is actively trying to detect and ban bots. When making/testing bots, never use your main account. The development process of writing bots is heavily based on trial and error, and mistakes can lead to your character looking suspicious or triggering bot-detection methods employed by Jagex.

Consider creating a new OSRS account for botting. You should do this while using a VPN, otherwise, your IP address will be linked to your new bot account. If you do not have a VPN, you can try a free product like [Windscribe](https://windscribe.com/) to get started. Note that free VPN services are usually not very reliable. If you are serious about botting, I'd recommend purchasing a more reputable VPN service.

## Help
If you need help at any point, feel free to ask for help in the [OSBC Discord](https://discord.gg/Znks7Smya4).

<br></br>

# Creating an OSRS Bot
This is an interactive tutorial that will walk you through the process of creating your first OSRS bot. It can be followed using a fresh OSRS account straight out of Lumby. As we move along, I'll provide explanations of the code and how it works.

If you intend to use OSBC for RSPS botting, it is recommended that you follow this tutorial anyways. The concepts are the same.

## Create the Bot File
1. In the `src/model/` folder, duplicate the `template.py` file and rename it to something meaningful. For example, `my_bot.py`.
2. Open this file in your editor and change the class name to something meaningful. It is best practice to prefix the class name with the game abbreviation. For example, `class OSRSMyBot(OSRSBot)`.

## Connect the Bot to the UI
1. To make sure your bot is recognized by the OSBC UI, you must add a reference to it in the `src/model/osrs/__init__.py` file. Add the following line to the file: 
   1. `from .my_bot import OSRSMyBot`
2. Run the `src/OSBC.py` file to display the UI. You should see your bot listed under the OSRS tab.
3. Close the UI for now.

## Understanding Bot Class Hierarchy
OSBC bots follow a hierarchical structure, where the `Bot` baseclass is at the top. It defines functionality that all bots have (E.g., play, stop, check HP, drop items, etc). `RuneLiteBot` is an extension of this class, providing functionality specific to bots operating on RL-based games (E.g., locating outlined objects/npcs). Furthermore, each *game* should have a baseclass that extends from either `Bot` or `RuneLiteBot`. Doing so will allow you to define game-specific functionality (E.g., use a custom teleport interface in an RSPS). Finally, each *bot* should extend from the appropriate game-specific baseclass.

You may be wondering why we need `OSRSBot` (the OSRS bot baseclass) since it is practically empty. It's important to note that all bots have a `game_title` attribute, which is used to decide where the bot appears on the UI. The `OSRSBot` class sets this attribute once so that all inheriting bots don't have to. Plus, it gives developers an opportunity to define game-specific functionality in the future, if necessary.

Within your bot, use the `self.` keyword to access any properties/features of parent classes. **Please look at `src/model/bot.py` and `src/model/runelite_bot.py` to see what functionality is available.**

## Understanding the Bot Template
The `template.py` file contains a basic bot skeleton. It is a good idea to start with this template and modify it as needed.

All bots have 4 mandatory functions:
```python
# imported modules here

class OSRSTemplate(OSRSBot):
    def __init__(self):
        '''Decides how the bot will appear on the UI.'''
        pass

    def create_options(self):
        '''Decides what option widgets will appear on options menu.'''
        pass

    def save_options(self, options: dict):
        '''Decides what to do with the values from the option menu.'''
        pass

    def main_loop(self):
        '''This function runs when the bot is started.'''
        pass
```

## Add Some Functionality
Let's add some functionality to our bot. In this section, we will make use of some OSBC utilities to locate and interact with objects on the screen.

### The Window & Mouse Utilities
By default, when a bot is started, OSBC scans your monitor for the game window, then performs a series of image-matching operations to locate various UI elements. This process is handled by the `Window` utility. All bots have a `win` property for accessing this information.

Let's add some code to our `main_loop` that moves the mouse around various UI regions. We can do this using the Mouse utility. All bots have a `mouse` property for doing so.

Since these utilities are innate to all bots, we can access them using the `self.` keyword.

```python
    def main_loop(self):
        # Setup APIs
        api_m = MorgHTTPSocket()
        api_s = StatusSocket()

        # Main loop
        start_time = time.time()
        end_time = self.running_time * 60
        while time.time() - start_time < end_time:

            # -- Perform bot actions here --
            self.mouse.move_to(self.win.game_view.get_center())
            time.sleep(1)
            self.mouse.move_to(self.win.minimap.get_center())
            time.sleep(1)
            self.mouse.move_to(self.win.control_panel.get_center())
            time.sleep(1)
            self.mouse.move_to(self.win.chat.get_center())
            time.sleep(1)

            self.update_progress((time.time() - start_time) / end_time)

        self.update_progress(1)
        self.log_msg("Finished.")
        self.set_status(BotStatus.STOPPED)
```

## Test it Out
1. Run the `src/OSBC.py` file to display the UI.
2. Navigate to the OSRS tab.
3. Click `Launch OSRS` to start the game. Locate the RuneLite executable if it is your first time. This launches the game with custom settings that OSBC needs to function.
   1. Log in to your account.
4. Select your bot from the list on the left.
5. Click `Play` or `Ctrl` to start the bot.
   1. You may need to configure the bot's options first. Click `Options` to do so.
6. Click `Stop` or `Ctrl` to stop the bot.
7. Change the size of your game window (either in Fixed or Resizable mode) and repeat step 5. This demonstrates how OSBC relocates UI elements on bot start.

As you can see, this will occur in a loop for as long as the user specified in the options.

## Add Some Log Messages
It's a good idea to let the user know what the bot is doing. All bots have a `log_msg()` function to do this. Let's add some.

```python
            # -- Perform bot actions here --
            self.log_msg("Moving mouse to game view...")
            self.mouse.move_to(self.win.game_view.get_center())
            time.sleep(1)
            self.log_msg("Moving mouse to minimap...")
            self.mouse.move_to(self.win.minimap.get_center())
            time.sleep(1)
            self.log_msg("Moving mouse to control panel...")
            self.mouse.move_to(self.win.control_panel.get_center())
            time.sleep(1)
            self.log_msg("Moving mouse to chat...")
            self.mouse.move_to(self.win.chat.get_center())
            time.sleep(1)
```

Test the bot again like before, but instead of launching RuneLite, just click `skip` at the OSRS Home View to unlock the scripts on the left. When you run the bot, you should see the log messages appear in the UI with timestamps.

## OSBC Geometry: Points and Rectangles
Everything in OSBC is defined in terms of `Points` and `Rectangles`. These are fairly simple data structures defined in `src/utilities/geometry.py`.

To better understand why we need them, let's look at the code we just wrote:
```python
self.mouse.move_to(self.win.game_view.get_center())
```
The `self.mouse.move_to()` function expects a pixel position as input. Pixels on screen can be represented as a `tuple` of `(x, y)` coordinates, or a `Point` object (which is just a glorified tuple that has some extra functionality).

The `self.win.game_view` property is a `Rectangle` object. It represents the area of the screen where the world is rendered. The `get_center()` function returns the center of the rectangle as a `Point`, which also happens to be the position of the player character.

Rectangles have other useful properties. You can access its width and height, it's top & left-most pixels, corner pixels, etc. Most importantly, you can access a random point within the rectangle using the `random_point()` function, which uses sophisticated randomization to emulate human-like patterns over time. It's also worth mentioning that Rectangles can be *screenshotted* using the `screenshot()` function. This is used during image-matching and OCR operations.

### Adjust the Bot to Use Random Points
Let's modify our bot to use random points instead of the center of the rectangle.

```python
            # -- Perform bot actions here --
            self.log_msg("Moving mouse to game view...")
            self.mouse.move_to(self.win.game_view.random_point())
            time.sleep(1)
            self.log_msg("Moving mouse to minimap...")
            self.mouse.move_to(self.win.minimap.random_point())
            time.sleep(1)
            self.log_msg("Moving mouse to control panel...")
            self.mouse.move_to(self.win.control_panel.random_point())
            time.sleep(1)
            self.log_msg("Moving mouse to chat...")
            self.mouse.move_to(self.win.chat.random_point())
            time.sleep(1)
```