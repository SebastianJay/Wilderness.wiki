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