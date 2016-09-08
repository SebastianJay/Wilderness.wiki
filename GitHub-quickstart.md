Version control
---
Version/source/revision control is a way of letting developers collaborate on projects. It's a powerful tool for managing changes in code, merging different versions of a document, and keeping a history. Some common version control systems are Git and Subversion.

Quickstart
---
First, sign up for an account on [GitHub](https://github.com/) if you haven't already. Then, make sure you are added as a collaborator so you have push access (the owner of the repo can add you).

Next, download Git -- go to https://windows.github.com/ or https://mac.github.com/ (if you have Linux or something else, I assume you know what you are doing).

After downloading, go to the homepage of this repo (i.e. click on "code" on the top bar or "Wilderness" on the top), and find the button "Clone in desktop" along the right sidebar. It's not the "Clone in desktop" button on this page -- that's for cloning this wiki. Anyway, GitHub should open up the application you just downloaded and create a local copy of the repository on your computer. You can find it if you search in your local disk (often it's at C:/Users/[YourName]/Documents/GitHub/Bounce-Game).

I recommend that those who are new to GitHub use the GUI (i.e. that application that was just opened) for commits. When you make a change in the folder that was just cloned (i.e. add or delete a file, change file contents), those changes will be reflected under "uncommitted changes" in the GUI. To commit (i.e. preserve) those changes, write a message describing what you did, and then hit "commit." After that, hit "sync" at the top (this will push your changes to remote servers, where everyone else can access them).

Tips for developers
---
Remember to **always** sync (i.e. pull remote changes) before working. When you are working, commit when you get to a stable state (i.e. the game is not broken), and remember to sync (i.e. push local changes) after working.

Review your changes before you commit. The GitHub GUI will list your changes out for you - sometimes, you may have inadvertently changed a file you didn't mean to commit; you can always exclude that file when this happens.

Most of the time developers can work off of the master branch -- the only exception is if you are pushing a feature that is not stable or will take a long time to implement. In that case, create a new branch and work from that, remembering to forward integrate from master from time to time.

If you do not like the GUI, you can use the command line interface (which is what Git was originally designed for). There is plenty of documentation online to help you with that.