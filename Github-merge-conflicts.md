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