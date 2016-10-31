Content for the game will be generated in a custom-developed markup language. If you use a Windows machine, then Notepad++ is the recommended text editor to do your writing on. Here are some steps to set up the Notepad++ environment so it's easier to work with.

1. Download Notepad++ (aka NPP) from their [website](https://notepad-plus-plus.org/download/v7.1.html). Install.
2. At the top menu, choose `Plugins`, and then `Plugin Manager` -> `Show Plugin Manager`. Select DSpellCheck and Explorer, and then select `Install`. Follow any prompts as needed.
3. To use DSpellCheck, go to `Plugins` -> `DSpellCheck` and ensure that `Spell Check Document Automatically` is checked. Misspelled words will have a red underline. Also, go to `Change Current Language` and ensure that `English (United States)` is checked.
4. To use Explorer, go to `Plugins` -> `Explorer` and select `Explorer` to open a tab on the left side. Within this tab, you can navigate to where the GitHub repo is on your local machine (something like `C:/Users/YourName/Documents/GitHub/Wilderness/`) and be able to switch between different files from there. Keep your work organized within the `scripts` folder.
5. Ensure word wrap is toggled with `View` -> `Word wrap`. Keep the wrapped lines aligned with the lines above through `Settings` -> `Preferences` -> `Editing` -> choose `Aligned` radio button within the `Line wrap` group.
6. Import the language document for syntax highlighting of your code. Do this with `Language` -> `Define your language...` -> select the `Import` button -> locate the `design/Wilderness.xml` file within the repo and `Open`. It will say "Import successful," but you may need to restart Notepad++ at this point to see a change. From now on, files with the `.txt` extension will load this language file automatically -- you can also set it manually with `Language` -> `Wilderness`.

Here's an image of what a completed setup might look like.

![Image here](https://raw.githubusercontent.com/SebastianJay/Wilderness/0685285e98ea2525438ed3aed1979a126ec529f0/design/npp_setup.png)