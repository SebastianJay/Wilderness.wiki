GitHub has a concept of branches, which allow people to work in parallel with fewer risks of conflict. We are going to go with a two-branch model: *master* for the stable build, and *dev* for developers to work on. This adds a new layer of complexity to our workflow, but ultimately the process should be smoother. When working, the process goes like this:

1. Switch to the *dev* branch in the GitHub GUI
![slide 1](https://raw.githubusercontent.com/SebastianJay/Wilderness/ec25506b4cdfc689ee2687cbce8c97dd80515228/lets_play/github/github_slide1.png)
2. Sync to pull changes from remote *dev* (if *master* is ahead of *dev*, then "Update from master" as well -- this should not be happening too often). Note that if you have uncommitted changes in your directory, you need to commit first.
![slide 2](https://raw.githubusercontent.com/SebastianJay/Wilderness/ec25506b4cdfc689ee2687cbce8c97dd80515228/lets_play/github/github_slide2.PNG)
3. Do work locally, and when finished, make a commit. Make as many local commits as you need.
![slide 3](https://raw.githubusercontent.com/SebastianJay/Wilderness/ec25506b4cdfc689ee2687cbce8c97dd80515228/lets_play/github/github_slide3.PNG)
4. When ready to merge your work, sync to push changes to remote *dev*
![slide 4](https://raw.githubusercontent.com/SebastianJay/Wilderness/ec25506b4cdfc689ee2687cbce8c97dd80515228/lets_play/github/github_slide4.PNG)
5. Notify Jay and he will review the changes and merge them into *master*
![slide 5](https://raw.githubusercontent.com/SebastianJay/Wilderness/ec25506b4cdfc689ee2687cbce8c97dd80515228/lets_play/github/github_slide5.PNG)

### Merge Conflicts
It is possible to get merge conflicts when multiple people are working on the same file at once. Say Alice and Bob are working on file game_state.py at once on the *dev* branch, and suppose the file looks like this:

```
class GameState:
    def __init__(self):
        pass
```

Suppose Alice then commits a change on *dev* and pushes it to the remote. Now it looks like this.

```
class GameState:
    def __init__(self):
        print("GameState is ready")
```

Suppose Bob has made a local commit before he pulls from *dev* with Alice's changes -- on his local branch the file looks like this.

```
class GameState:
    def __init__(self):
        print("GameState is preparing itself")
```

When Bob then tries to pull from *dev*, he will run into merge conflicts, because the third line is different on his version than the remote version, and there is no automatic way to reconcile the two. Therefore, it is up to Bob to decide how the third line should be written.

Git will add markup to a file during a merge conflict to allow you to compare the local and remote parts of the file that differ. The conflicted file will look something like this:

```
class GameState:
    def __init__(self):
<<<<<<< (the local version)
        print("GameState is preparing itself")
=======
        print("GameState is ready")
>>>>>>> (the remote version)
```

Bob must remove the markup with `<<<`, `===`, and `>>>` and fix the conflict himself. When this is done, he will be able to commit locally again, and then push if need be (**NOTE**: as of now, I am unsure if/how the GUI supports merge conflicts. If they must be fixed manually, go into the text file and change it yourself. Then `git add /path/to/conflicted/file` from the command line and you should be able to commit it). The final file, after Bob fixes it, might look like this:

```
class GameState:
    def __init__(self):
        print("GameState is preparing itself, and will be ready soon")
```