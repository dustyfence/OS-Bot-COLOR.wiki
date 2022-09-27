# Getting Started

This tutorial will walk you through the basics of creating your first OSBC bot. While not required, it is helpful to understand the basics of object-oriented programming (classes, objects, methods, etc.). If you are not familiar with these concepts, just do your best to follow along with the tutorials and you will eventually get the hang of it.

Alternatively, consider watching the official video tutorials on YouTube for a more detailed explanation of the concepts as they are introduced. **(Coming soon)**

Before beginning, please consider reading the [Design](Design.md) document to get a better understanding of the overall design of OSBC.

If you need help at any point, feel free to ask for help in the [OSBC Discord](https://discord.gg/Znks7Smya4).

## Development Environment Setup (Windows only)
1. Download and install [Visual Studio Code](https://code.visualstudio.com/Download), or your IDE of choice.
2. Clone/download the OSRS Bot COLOR repository.
   1. If you are new to Git, download and install [GitHub Desktop](https://desktop.github.com/). Create an account when prompted if you do not have one already.
   2. Run GitHub Desktop, click `file` in the top-left corner and select `clone repository`. In the URL section, insert `https://github.com/kelltom/OSRS-Bot-COLOR.git`.
   3. Click `clone` and select a location to save the repository.
3. Open the repository folder in a terminal window. If you are using Visual Studio Code, you can do this by running VS Code, clicking `file` in the top-left corner, selecting `open folder`, then selecting the newly cloned `OSRS-Bot-COLOR` folder. Then, select `view` in the top-left menu, then `terminal` to open a terminal window. Type the following commands into the terminal to install the required dependencies:
   1. Create a virtual environment. ```python -m venv env```
      1. If this fails, make sure you have Python installed on your computer and try again. You can download it [here](https://www.python.org/downloads/). In the installation wizard, be sure to select the option to add Python to your PATH (a simple checkbox).
   1. Activate the newly created virtual environment. ```.\env\Scripts\activate```
   2. Install the depedencies. ```pip install -r requirements.txt```
4. Open the project folder in your IDE. If you took the VS Code route, this should already be done.
5. Run `OSRS Bot COLOR.py`.
   1. In VS Code, you can do this by navigating to the `OSRS Bot COLOR.py`  file in the explorer on the left (found in the `./src/` folder), clicking it, then clicking the green `run` button in the top-right corner.
   
The program should run, and you should see the user interface. You can close this interface for now.

## Safety
It's important to understand that Jagex is actively trying to detect and ban bots. When making/testing bots, never use your main account. The development process of writing bots is heavily based on trial and error, and mistakes can lead to your character looking suspicious or triggering bot-detection methods employed by Jagex.

Consider creating a new account to use for botting. You should do this with a VPN, otherwise your IP address will be linked to your new bot account. If you do not have a VPN, consider using [Windscribe](https://windscribe.com/) to get started. Note that free VPN services are usually not reliable. If you are serious about botting, consider purchasing a more reputable VPN service. If you're *very* serious about botting, consider using a virtual machine.

