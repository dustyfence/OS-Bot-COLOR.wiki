
1. If you are testing a RuneLite bot, make sure RuneLite has been launched via OSBC.
2. Make sure your bot's options have been initialized with values in its `__init__()` function.
3. Open `src/OSBC.py` and scroll to the bottom of the file.
4. You'll see some code saying `if __name__ == "__main__":`. This is the entry point for the program. By modifying a few lines here, we can force `OSBC.py` to run our bot immediately.
5. Read & address each comment carefully, they tell you exactly what you need to do.