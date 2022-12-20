# Developer Setup
## <img height=20 src="Images/Tutorials/windows_logo.png"/> Windows
1. Install [Python 3.10](https://www.python.org/downloads/release/python-3109/) *(newer versions are not compatible)*
2. Clone/download this repository
3. Open the project folder in your IDE (VS Code preferred)
4. Open the repository folder in a terminal window
   1. Create a virtual environment ```python -m venv env``` or ```py -m venv env``` if you have multiple versions of Python installed
   2. Activate the newly created virtual environment ```.\env\Scripts\activate```
   3. Install the depedencies ```pip install -r requirements.txt```
5. Run `./src/OSBC.py` *(may need to restart IDE for it to recognize installed dependencies)*
---------
## <img height=20 src="Images/Tutorials/linux_logo.png"/> Linux
Please only use Linux if you know what you're doing. OSBC has only been tested in Ubuntu v22.04.
1. Make sure your GNOME display server is running Xorg. [See here for instructions](https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/).
   1. You may need to run `sudo apt-get install xorg-dev`
2. Run the following commands:
   1. `sudo apt update`
   2. `sudo apt install build-essential`
   3. `sudo apt install python3-dev` (ensure Python 3.10 is installed)
3. Clone the repository and navigate to the project folder in your terminal. Run the following commands:
   1. Create a virtual environment `python3 -m venv env`
   2. Activate the virtual environment `. env/bin/activate`
   3. Install the dependencies `pip install -r requirements.txt`
4. Run `./src/OSBC.py`
   1. If you encounter a Tkinter error, run `sudo apt install python3-tk`
---------

<br></br>

**An official tutorial is under construction. Please check back soon.**

<!-- # Getting Started

This tutorial will walk you through the basics of creating your first OSBC bot. It is helpful to understand the basics of object-oriented programming ([variables](https://www.w3schools.com/python/python_variables.asp), [for loops](https://www.w3schools.com/python/python_for_loops.asp), [while loops](https://www.w3schools.com/python/python_while_loops.asp), [functions](https://www.w3schools.com/python/python_functions.asp) and [classes](https://www.w3schools.com/python/python_classes.asp)). If you are not familiar with these concepts, click those links and briefly read through them to get a general idea, and do your best to follow along with the tutorial below.

_If you're a complete beginner and find this guide hard to follow, consider watching the [official video tutorials]() on YouTube instead. **(Coming soon)**_

Before beginning, please read the [Design](https://github.com/kelltom/OSRS-Bot-COLOR/wiki/Design) document to better understand the architecture of OSBC.

If you need help at any point, feel free to ask for help in the [OSBC Discord](https://discord.gg/Znks7Smya4).

## Development Environment Setup (Windows only)
1. Download and install [Visual Studio Code](https://code.visualstudio.com/Download), or your IDE of choice.
2. Clone/download the OSRS Bot COLOR repository.
   1. If you are new to Git, download and install [GitHub Desktop](https://desktop.github.com/). Create an account when prompted if you do not have one already.
   2. Run GitHub Desktop, click `file` in the top-left corner and select `clone repository`. In the URL section, insert `https://github.com/kelltom/OSRS-Bot-COLOR.git`.
   3. Click `clone` and select a location to save the repository.
3. Open the repository folder in a terminal window. If you are using Visual Studio Code, you can do this by running VS Code, clicking `file` in the top-left corner, selecting `open folder`, then selecting the newly cloned `OSRS-Bot-COLOR` folder. Then, select `view` in the top-left menu, then `terminal` to open a terminal window. Type the following commands into the terminal to install the required dependencies:
   1. Create a virtual environment. ```python -m venv env```
      1. If this fails, make sure you have Python installed on your computer and try again. You can download it [here](https://www.python.org/downloads/release/python-3106/). In the installation wizard, be sure to select the option to add Python to your PATH (a simple checkbox).
   1. Activate the newly created virtual environment. ```.\env\Scripts\activate```
   2. Install the dependencies. ```pip install -r requirements.txt```
4. Open the project folder in your IDE. If you took the VS Code route, this should already be done.
5. Run `OSRS Bot COLOR.py`.
   1. In VS Code, you can do this by navigating to the `OSRS Bot COLOR.py`  file in the explorer on the left (found in the `./src/` folder), clicking it, then clicking the green `run` button in the top-right corner.
   
The program should run, and you should see the user interface. You can close this interface for now.

## Safety
It's important to understand that Jagex is actively trying to detect and ban bots. When making/testing bots, never use your main account. The development process of writing bots is heavily based on trial and error, and mistakes can lead to your character looking suspicious or triggering bot-detection methods employed by Jagex.

Consider creating a new OSRS account for botting. You should do this while using a VPN, otherwise, your IP address will be linked to your new bot account. If you do not have a VPN, you can try a free product like [Windscribe](https://windscribe.com/) to get started. Note that free VPN services are usually not very reliable. If you are serious about botting, I'd recommend purchasing a more reputable VPN service.

# Your First Bot
Now that you have your development environment set up, it's time to write your first bot. This will be a simple woodcutting bot that demonstrates the use of color monitoring, tag detection, and optical character recognition. It will walk to the nearest tree, chop it down, repeat, then drop the logs when the inventory is full. This tutorial assumes you understand the *very basics* of programming as mentioned at the top of this page.

## Create the Bot class
In OSBC, Bots are represented as classes. You can think of a class as a _blueprint_. We are making a blueprint for our bot; one that explains how the bot should appear to the user, what options the bot has, and what it should do when the user presses "Play". _If you need a more detailed refresher on classes and objects, give [this](https://www.learnbyexample.org/python-classes-and-objects/) a quick read (3-minutes)._

1. In your editor, navigate to `./src/model/osrs/`.
2. Create a new file here called `woodcutter.py`.
3. In the same folder, click the `example_bot.py` file, copy all of its contents (CTRL + A) and paste them into the `woodcutter.py` file.

The `ExampleBot` class is the simplest template for a bot. Copying its contents gives us a place to start with our custom bot. All bots have 2 mandatory properties, and 4 mandatory functions/methods:

*Your code will look different, this is simplified for demonstration.*
```python
class ExampleBot(Bot):

   # 1st mandatory function
   def __init__(self):
      title = "Title here."  # 1st mandatory property
      description = ("Description here.")  # 2nd mandatory property
      super().__init__(title=title, description=description)

   # 2nd mandatory function
   def create_options(self):
      pass

   # 3rd mandatory function
   def save_options(self, options: dict):
      pass

   # 4th mandatory function
   def main_loop(self):
      pass
```
We'll figure out what all of this means as we convert this template into a woodcutting bot.

## Modify the Class Name & Imports
1. At the top of the file, make sure the import statements match the example below.
2. Change the class name from `ExampleBot` to `OSRSWoodcutter`.
3. In the brackets, replace `Bot` with `RuneLiteBot`. We'll explain this later.

```python
from model.runelite_bot import RuneLiteBot
from model.bot import BotStatus
import time

class OSRSWoodcutter(RuneLiteBot):
```

## Modify the Init Function
The first function is called the *constructor*. This chunk of code is executed when we want to create an _object_ for this bot; the `__init__()` function 'constructs' this blueprint into something we can actually use. It is inside this function that we define the properties/options of our bot.

1. Change the value of the `title` variable to "Woodcutter".
2. Change the value of the `description` variable to "This bot will chop tagged trees until the inventory is full, then drop the logs."
3. Leave the rest of the function as is.

You should now have something like:
```python
class OSRSWoodcutter(RuneLiteBot):
   def __init__(self):
      title = "Woodcutter"
      description = ("This bot will chop tagged trees until the inventory is full, then drop the logs.")
      super().__init__(title=title, description=description)
      self.running_time = 0  # <-- this is a property
      self.multi_select_example = None  # example
      self.menu_example = None  # example
```

For now, we are going to ignore the rest of the functions. We'll come back to them later.

## Connect the Bot to the UI
Now that we have a new bot class, we need to create an instance of it and connect it to the UI.

1. Open `./src/model/osrs/__init__.py` in your editor and add the line below. In simple terms, this allows other parts of the program to access the `OSRSWoodcutter` class.

```python
from .woodcutter import OSRSWoodcutter
```

2. Open `./src/OSRS Bot COLOR.py` in your editor. Near the line-100 mark, you should see the following code:

```python
      # ----- Old School RuneScape (OSRS) Bots -----
      self.models["ExampleBot"] = ExampleBot()
      self.models["ExampleBot"].set_controller(self.controller)
      self.btn_map["OSRS"].append(self.__create_button("ExampleBot"))
```

3. Copy these 3 lines and paste them below itself. Change the lines accordingly:

```python
      self.models["OSRSWoodcutter"] = OSRSWoodcutter()
      self.models["OSRSWoodcutter"].set_controller(self.controller)
      self.btn_map["OSRS"].append(self.__create_button("OSRSWoodcutter"))
```

The first line of code creates an instance of our `OSRSWoodcutter` class (which calls its `__init__()` function), adds it to the master-list of bots. The second line allows the bot to communicate with the UI and vice-versa. The third line creates a button for the bot in the UI's OSRS category. This is boilerplate code, and will be the same for every bot you create.

4. Save the changes and run `OSRS Bot COLOR.py` by clicking the green "Play" button at the top of your editor. Use the UI to navigate to the OSRS category, and you should see a button for the new Woodcutter bot. This button is disabled until you address the RuneLite warning:
   1. Click the `Replace Settings` button.
   2. Navigate to your RuneLite config folder, typically in `C:\Users\YOUR_USERNAME\.runelite\`.
   3. Double-click the `settings.properties` file to replace your RuneLite plugin settings with OSBC's settings. If you want to save your existing settings, save a copy of `settings.properties` before replacing it.
5. Select the Woodcutter bot button and play around with the UI. You should see the title and description you defined earlier. If you open the Options menu, you can see options for each of the additional properties defined in the `__init__()` function. The 2nd and 3rd mandatory functions of a bot are responsible for creating and saving these options - we'll do that later.
6. Close OSBC for now.

## Set Up the Main Loop Function

1. Open `./src/model/osrs/woodcutter.py` in your editor.
 
The `main_loop()` function is where the bulk of the bot's logic will be. When the "Play" button is pressed on the UI, this is the function that will run.

As you have likely noticed, this function has a large block-commented section. This is a set of instructions explaining the responsibilities we have as bot writers to make a proper bot.

Beneath this comment, we have our bot's logic (which is also heavily commented, step-by-step). We're going to be deleting most of this, so before we do, consider giving it a read-through first.

2. Within `main_loop()` function, delete everything except the few lines shown below. Add any lines that are missing.

```python
def main_loop(self):
   '''
   Leave this giant block comment as is. We might want to refer to it later.
   '''
   # --- CLIENT SETUP ---

   # --- RUNTIME PROPERTIES ---

   # --- MAIN LOOP ---
   start_time = time.time()
   end_time = self.running_time * 60
   while time.time() - start_time < end_time:
      pass
   
   # If the bot reaches here it has completed its running time.
   self.update_progress(1)
   self.log_msg("Bot has completed all of its iterations.")
   self.set_status(BotStatus.STOPPED)
```

3. Under `# --- CLIENT SETUP ---`, add the following lines:

```python
self.setup_client(window_title="RuneLite",
                  set_layout_fixed=True,
                  logout_runelite=True,
                  collapse_runelite_settings=True)
```

This function is responsible for setting up the game client window when you press "Play". It takes care of a few things:

- Looks for a window titled "RuneLite" and sets it as the focused window.
- Changes your display settings to "Fixed" mode.
- Logs you out of RuneLite so that it does not use your personal plugin configuration.
- Collapses the plugin panel.
- Moves the client to the top-left of your screen.
- Resizes the window.

If you were using this function to set up an RSPS client, you'd replace "RuneLite" with the name of your RSPS client window.

4. Under `# --- RUNTIME PROPERTIES ---`, add the following line:

```python
self.logs_cut = 0
```

We'll use this variable to keep track of how many logs we've cut.

5. Under `# --- MAIN LOOP ---`, look at the existing code:

```python
start_time = time.time()
end_time = self.running_time * 60
while time.time() - start_time < end_time:
   pass
```

This code is responsible for looping the bot for the specified amount of time. This is also boilerplate code (I.e., it's the same for most bots, and you won't need to change it). When the user chooses how long the bot should run for (using the Options menu), the `self.running_time` property is updated with the user's choice in minutes. This code uses that property to determine how long the bot should run for. All you need to know is that the code beneath this while-loop will keep looping over and over until the bot has run for `{running_time}` minutes.

This might be confusing, because `time.time()` actually returns the number of seconds since *January 1st, 1970*. See the images below for a demonstration of how this code is working.

![time_time()](https://user-images.githubusercontent.com/44652363/192868270-a694e208-9f26-46f5-b0f6-491e0adb060e.png)

![time while loop example](https://user-images.githubusercontent.com/44652363/192868293-0f569e00-adff-4e36-a04c-151c7c51a78e.png)

## Write the Bot's Logic

Now it's time to tell the bot what to do. The best way to do this is to first write out the steps your bot must take in written words, and then translate that into code. This is called "pseudocode".

1. Write pseudocode for your bot under the while loop condition. Here is an example of what it might look like:

```python
def main_loop(self):
   '''
   Large block comment here.
   '''
   # --- CLIENT SETUP ---
   self.setup_client(window_title="RuneLite",
                     set_layout_fixed=True,
                     logout_runelite=True,
                     collapse_runelite_settings=True)

   # --- RUNTIME PROPERTIES ---
   self.logs_cut = 0

   # --- MAIN LOOP ---
   start_time = time.time()
   end_time = self.running_time * 60
   while time.time() - start_time < end_time:
      # 1. If inventory is full, drop inventory. Increment logs_cut counter by 28.

      # 2. Locate the nearest tagged tree.

      # 3. Click the tree.

      # 4. While the player is chopping the tree, wait.

      # 5. Return to start of the loop.
   
   # If the bot reaches here it has completed its running time.
   self.update_progress(1)
   self.log_msg("Bot has completed all of its iterations.")
   self.set_status(BotStatus.STOPPED)
```

### OSBC Features (Inheritance & Utilities)

Translating this into code is where things get tricky. OSBC has many utilities and built-in functions to get the job done.

Remember when we created the `OSRSWoodcutter` class? We put `(RuneLiteBot)` in brackets after the name. This means that `OSRSWoodcutter` inherits all of the functions and properties of the `RuneLiteBot` class found in `./src/model/runelite_bot.py`. This is why we can call `self.setup_client()` in our `main_loop()` function. `setup_client()` is a function defined in `RuneLiteBot`, and since `OSRSWoodcutter` inherits from `RuneLiteBot`, it can use that function. Using the keyword `self` is similar to saying, *"the following function is defined somewhere in my object, either in this class, or my parent classes"* -- without it, Python won't know where to look for that function. Go read through that file to see what other functions are available. For woodcutting, we are going to make use of the `get_nearest_tag()` function, as well as `drop_inventory()`, and possibly more.

It's also worth noting the `RuneLiteBot` inherits from `Bot`, found in `./src/model/bot.py`. This class contains the properties and functionality common to *all* bots, no matter if they rely on RuneLite or not. This includes the `self.log_msg()` function, which is used to log messages to the UI, or the `self.set_status()` function, which is used to change the bot's status.

These parent classes make use of *utilities*. Utilities are organized chunks of code that perform various complex tasks. For example, the `MouseUtils` utility is responsible for moving the mouse, clicking, and trying to do so in a human-like manner. The `Runelite_CV` utility contains a set of functions that use computer vision to take screenshots, isolate color, calculate the center of outlines, search for images, etc. The `RuneLiteBot` class takes these complex utility functions and *uses their results* to simplify repetative tasks -- like `self.get_nearest_tag()`. As a bot writer, you don't need to know all the math behind what makes `get_nearest_tag()` work - you just need to know how to make use of what it produces.

See the diagram below for a visual representation of the inheritance and utility relationships.

![Simple Bot Class Diagram](https://user-images.githubusercontent.com/44652363/192869655-31e39bc0-dd69-4a6b-9117-6f202d7284b4.png)

### Checking if the inventory is full

The first thing the bot should do when it enters its loop is check if the inventory is full. How will it know? Well, we can check if there is an item in the last inventory slot. If there *is*, we can assume the inventory is full and proceed to drop it.

When the bot starts and finishes setting up the client, we should record the color of the last inventory slot. This is the color of the slot when it is empty.

1. Make sure the Inventory tab is selected. We'll include this in the `# --- CLIENT SETUP ---` section. Use the mouse utility to click the Inventory tab. Luckily, the coordinates of the Inventory tab button are already defined in `RuneLiteBot` as `cp_inventory`.

```python
def main_loop(self):
   # --- CLIENT SETUP ---
   self.setup_client(window_title="RuneLite",
                     set_layout_fixed=True,
                     logout_runelite=True,
                     collapse_runelite_settings=True)
   
   self.mouse.move_to(self.cp_inventory)
   self.mouse.click()
```

2. Now we can record the color of the last inventory slot. Add the following lines to the `# --- RUNTIME PROPERTIES ---` section.

```python
# --- RUNTIME PROPERTIES ---
self.logs_cut = 0
last_inv_slot = self.inventory_slots[6][3]
last_slot_color_empty = pag.pixel(last_inv_slot.x, last_inv_slot.y)
```

`self.inventory_slots` is exactly what it sounds like. It is a list of the center pixel of each inv slot. The square brackets after `self.inventory_slots` are used to access a specific element in the list. `[6][3]` means *"get me the slot in the last row, and the last column"*.
   
![inventory slots](https://user-images.githubusercontent.com/44652363/193130766-d8134109-a815-4e5f-89d1-eacf97e8875a.png)

`pag.pixel()` is a function from the `pyautogui` library. It takes the x and y coordinates of a pixel and returns the color of that pixel. We can use this to record the color of the last inventory slot when it is empty.

3. Make sure to import the `pyautogui` library at the top of the file:

```python
# Add this to top of file
import pyautogui as pag
```

4. Add code to check if the inventory is full. If the current color of the last inventory slot is not the same as the empty color, there must be an item there. Therefore, drop inventory.

```python
# --- MAIN LOOP ---
start_time = time.time()
end_time = self.running_time * 60
while time.time() - start_time < end_time:
   # 1. If inventory is full, drop inventory. Increment logs_cut counter by 28.
   if pag.pixel(last_inv_slot.x, last_inv_slot.y) != last_slot_color_empty:
      self.drop_inventory()
      self.logs_cut += 28
      self.log_msg(f"Logs cut: {self.logs_cut}")
      time.sleep(1)  # Wait 1 second after dropping before continuing
```

We're going to increment the `logs_cut` counter by 28 because the inventory can hold 28 logs at a time. This is a simple way to keep track of how many logs we've cut. We also use `self.log_msg()` to send the number of logs cut to the UI. There are more robust ways of doing this, but this is a simple way to get the job done for now.

### Locating the nearest tagged tree

Now we need to locate the nearest tagged tree. We can use the `get_nearest_tag()` function for this. All we need to do is tell it what color to look for. When we replaced the RuneLite settings file, this changed Object Markers to be pink. This color is already defined in `RuneLiteBot` as `TAG.PINK`.

1. Add code for the second step of the while loop:

```python    
   # 2. Locate the nearest tagged tree.
   tree = self.get_nearest_tag(self.TAG_PINK)
   if tree is None:
      time.sleep(1)
      continue
```

If a tagged tree is found, the variable `tree` will contain the center pixel of the tree represented as a `Point` (a [tuple](https://www.w3schools.com/python/python_tuples.asp) with x and y coordinates). If no tagged tree is found, `tree` will be `None`. If that's the case, we'll just wait one second and return to the top of the loop and try again.

### Click the tree

1. Add code to move the mouse to the tree and click.

```python
   # 3. Click the tree.
   self.mouse.move_to(tree)
   self.mouse.click()
   self.log_msg("Clicking tree...")  # tell the UI you clicked the tree
   time.sleep(3)  # wait 3 seconds for player to start chopping
```

2. Hover your cursor over the `move_to(tree)` function call. This will show you all of the options you can provide this function. We can tell the bot to move the cursor for a certain duration, add variance to the destination, and more. If you leave it as is, it will use default values for each.
   1. Let's add a bit of variation to make the bot look more human. Change to the following:

```python
   # 3. Click the tree.
   self.mouse.move_to(point=tree,
                      duration=0.3,
                      destination_variance=3,
                      time_variance=0.001,
                      tween='rand')
   self.mouse.click()
   self.log_msg("Clicking tree...")
   time.sleep(3)
```

### Wait until player is done chopping

One way to determine if the player is done chopping is to use *optical character recognition* (OCR). `RuneLiteBot` has a function called `is_player_doing_action()` that will check the Information panel in the top-left of the game client for text relating to a task we are doing.

1. Tell your bot to check if "Woodcutting" is in the Information panel. This will return false if the word "Not" is detected.

```python
   # 4. While the player is chopping the tree, wait.
   timer = 0
   while self.is_player_doing_action("Woodcutting"):
      if timer % 5 == 0:  # every 5 seconds, let UI know we are still chopping
         self.log_msg("Chopping tree...")
      time.sleep(2)  # wait 2 seconds
      timer += 2  # increment timer by 2 seconds
   self.log_msg("Idle...")
```

We've added some additional code here to provide more information to the user. Every 5 seconds, we'll tell the UI that we are still chopping. Once the player is done chopping, we'll tell the UI that we are idle.

## Polishing the Bot

Before we begin testing, we should refer back to the large block comment instructions at the top of `main_loop()` to ensure our bot is ready to go. We should improve the following:

- Checking for status changes
- Updating the progress for the UI

(**NOTE: We are working on a solution that doesn't force developers to do this.**)

Status checking is important. When the user presses "Play", "Pause", or "Stop" on the UI, this changes the bot's `status` property. Therefore, for our bot to react, we should be checking for changes in this variable frequently. Luckily, it's simple to do.

1. Add the boilerplate status-checking code throughout the bot loop. We don't have to do anything else.

```python
if not self.status_check_passed():
   return
```

2. Add code to update the progress bar.
   
```python
self.update_progress((time.time() - start_time) / end_time)
```

Your loop should now look something like this:

```python
# --- MAIN LOOP ---
start_time = time.time()
end_time = self.running_time * 60
while time.time() - start_time < end_time:

   if not self.status_check_passed():  # !!! ADDED !!!
      return

   # 1. If inventory is full, drop inventory. Increment logs_cut counter by 28.
   if pag.pixel(last_inv_slot.x, last_inv_slot.y) != last_slot_color_empty:
      self.drop_inventory()
      self.logs_cut += 28
      self.log_msg(f"Logs cut: {self.logs_cut}")
      time.sleep(1)  # Wait 1 second after dropping before continuing
   
   self.update_progress((time.time() - start_time) / end_time)  # !!! ADDED !!!

   if not self.status_check_passed():  # !!! ADDED !!!
      return

   # 2. Locate the nearest tagged tree.
   tree = self.get_nearest_tag(self.TAG_PINK)
   if tree is None:
      time.sleep(1)
      continue

   # 3. Click the tree.
   self.mouse.move_to(point=tree,
                      duration=0.3,
                      destination_variance=3,
                      time_variance=0.001,
                      tween='rand')
   self.mouse.click()
   self.log_msg("Clicking tree...")
   time.sleep(3)

   if not self.status_check_passed():  # !!! ADDED !!!
      return

   # 4. While the player is chopping the tree, wait.
   timer = 0
   while self.is_player_doing_action("Woodcutting"):
      if not self.status_check_passed():  # !!! ADDED !!!
         return
      self.update_progress((time.time() - start_time) / end_time) # !!! ADDED !!!
      if timer % 5 == 0:
         self.log_msg("Chopping tree...")
      time.sleep(2)
      timer += 2
   self.log_msg("Idle...")

   # 5. Return to start of the loop.
```

## Testing the Bot

1. Verify that your `main_loop()` function looks like this:

```python
   def main_loop(self):
      '''You can remove this block comment now if you want.'''
      # --- CLIENT SETUP ---
      self.setup_client(window_title="RuneLite",
                        set_layout_fixed=True,
                        logout_runelite=True,
                        collapse_runelite_settings=True)
      
      self.mouse.move_to(self.cp_inventory)
      self.mouse.click()

      # --- RUNTIME PROPERTIES ---
      self.logs_cut = 0
      last_inv_slot = self.inventory_slots[6][3]
      last_slot_color_empty = pag.pixel(last_inv_slot.x, last_inv_slot.y)

      # --- MAIN LOOP ---
      start_time = time.time()
      end_time = self.running_time * 60
      while time.time() - start_time < end_time:

         if not self.status_check_passed():
            return

         # 1. If inventory is full, drop inventory. Increment logs_cut counter by 28.
         if pag.pixel(last_inv_slot.x, last_inv_slot.y) != last_slot_color_empty:
            self.drop_inventory()
            self.logs_cut += 28
            self.log_msg(f"Logs cut: {self.logs_cut}")
            time.sleep(1)  # Wait 1 second after dropping before continuing
         
         self.update_progress((time.time() - start_time) / end_time)

         if not self.status_check_passed():
            return

         # 2. Locate the nearest tagged tree.
         tree = self.get_nearest_tag(self.TAG_PINK)
         if tree is None:
            time.sleep(1)
            continue

         # 3. Click the tree.
         self.mouse.move_to(point=tree,
                            duration=0.3,
                            destination_variance=3,
                            time_variance=0.001,
                            tween='rand')
         self.mouse.click()
         self.log_msg("Clicking tree...")
         time.sleep(3)

         if not self.status_check_passed():
            return

         # 4. While the player is chopping the tree, wait.
         timer = 0
         while self.is_player_doing_action("Woodcutting"):
            if not self.status_check_passed():
               return
            self.update_progress((time.time() - start_time) / end_time)
            if timer % 5 == 0:  # every 5 seconds, let UI know we are still chopping
               self.log_msg("Chopping tree...")
            time.sleep(2)  # wait 2 seconds
            timer += 2  # increment timer by 2 seconds
         self.log_msg("Idle...")

         # 5. Return to start of the loop.
      
      # If the bot reaches here it has completed its running time.
      self.update_progress(1)
      self.log_msg("Bot has completed all of its iterations.")
      self.set_status(BotStatus.STOPPED)
```

2. In your editor, open `OSRS Bot COLOR.py` and run the file. You should see the UI pop up.
3. Click `OSRS` on the game selection dropdown.
4. Click `Skip` on the RuneLite warning screen (assuming you have replaced the settings in previous steps).
5. Click the Woodcutter bot in the bot list.
6. Click the `Options` button to configure the bot. Set a running time of 1 minute.
   1. Ignore the other options, they are just examples.
   2. Click Save.
7. Open RuneLite and log into your OSRS account. Remember the safety tips from the beginning of this tutorial.
8. Equip your axe, empty your inventory, and move between multiple trees.
9. Hold `Shift` and right-click the trees, selecting `Mark object` on each. The trees should be outlined in pink.
10. Press "Play" on the OSBC UI. The bot should begin configuring your client and then start chopping trees.
    1.  Hold the `ESC` key to stop the bot at any time.
    2.  If your bot is unable to stop or behaving strangely, close the OSBC app (if you do not have control of your mouse, use `Alt + F4` to close the game, or `WIN + D` to minimize all apps).
    3.  It is the developer's responsibility to ensure that the bot can abort gracefully. Consider adding checks in your loop to halt the bot if it cannot detect a tree for a certain amount of time.

If your bot is not dropping items correctly, make sure to enable `Shift-click drop` in the game's settings. This is no longer a RuneLite feature, so OSBC cannot edit it automatically.

If you are having trouble, please reach out in the [OSBC Discord](https://discord.gg/Znks7Smya4), or [create an issue on GitHub](https://github.com/kelltom/OSRS-Bot-COLOR/issues/new/choose).

-------

_Please remember that the project is still young, and developing bots will get easier with time. We are always working on ways to reduce the amount of code required for a good bot._

**Sections to add: Options Menu Config, Testing Without UI** -->