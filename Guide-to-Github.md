# Summary
This is a guide to help you get started in pulling down and making changes to the DomSim ink repo.

This guide assumes you are using Fork. You can do similar things with SourceTree, but the screenshots here won’t line up. The GitHub Client is quite a bit different, but should have the same terminology.

Once you have pulled the repo, you may want to know more about the /commands and [choices] available in Dom Sim. We have a DomSim Guide to Ink Script just for such an occasion.


# Create a GitHub Account
If you haven’t already, create a GitHub account that you want to commit from.


# Fork the Repo
Assuming you want to potentially submit changes to us, you’ll need to create a ‘fork’ of the DomSim ink repo. While logged into your GitHub account:

1. Go to this web page: https://github.com/deviant-dev/dominatrix-simulator-ink
2. Click the ‘Fork’ button in the upper right corner.
3. You should now have your own version of the repo under your account name (replace <you> with your account name):

![1](https://user-images.githubusercontent.com/12089633/235486585-d7aedf95-2e27-4f3a-b2ab-a7ade141ab8b.png)


# Clone Repo
1. In Fork, go to ‘File > Clone…’
 
![2](https://user-images.githubusercontent.com/12089633/235486626-cb115a40-4679-4f10-bf7f-526b8a7f5287.png)

2. Put in your forked URL and click ‘Test Connection’. If asked, let GitHub give Fork authorization to access your GitHub account.
 
![3](https://user-images.githubusercontent.com/12089633/235486654-dfb65372-f9b3-4434-b210-d6dfcb9bd5fb.png)

3. Once it’s complete, you should be able to see all the commits in the client:
 
![4](https://user-images.githubusercontent.com/12089633/235486684-61dc598d-1f3b-4506-8d01-1d89c0b8328c.png)

# Set Up Inky to Open Ink Files
1. Navigate to your new DomSim Ink files (it’ll be in the folder you specified in step 2 above)
2. Open the <repo>/ink folder
3. Double-click on the <repo>/ink/_web.ink file (or ‘Right-click Menu > Open with… > Choose another app’ if you’ve used a different Inky before).
4. Expand ‘More Apps’ at the bottom of the suggested application list
5. Locate the Inky.exe that came with your repo:
<repo>/Inky/Inky.exe

As long as that Inky.exe is the default app for .ink files, you should be able to double-click on <repo>/ink/_web.ink from now on.


# Create a New Branch
As you make changes, you’ll want to commit your changes. It’s best to do this from your own branch rather than the ‘master’ branch, so they’ll be ready to submit as a pull request.

First, you’ll need a branch to commit to.

⦁	Create a new branch by clicking to ‘New Branch’ button along the top row.
 
![5](https://user-images.githubusercontent.com/12089633/235486730-9960234b-2c15-4a81-a021-30a26c520c86.png)

⦁	Add in the name of your branch with ‘feature/’ or ‘fix/’ or ‘cleanup/’ as a prefix so it’ll be in a ‘folder’ and name it with dashes for spaces:
![6](https://user-images.githubusercontent.com/12089633/235486752-4b2c7975-ec97-423d-ad8c-535c27cecaf3.png)

 
# Commit Changes to a Branch
Once you have a branch and you’ve changed the ink files with Inky, you’ll want to commit them to the repo for safe keeping. Here’s how to make a commit:
 
![7](https://user-images.githubusercontent.com/12089633/235486794-4a588950-b13c-4ee8-81b9-4ff7ee264405.png)

1. Click on ‘Changes’
2. Select files you want to commit and select ‘Stage’ or just double-click them. (You can even select specific parts of files if you like.
3. Add a comment that says what changed with optional extended description.
4. Click the ‘Commit’ button in the lower right corner


# Create Pull Request
Once your changes are ready, you can create a pull request:
1. Right-click on your branch and select ‘Push and Create Pull Request on ‘origin’...’
 
![8](https://user-images.githubusercontent.com/12089633/235486825-bb63183a-7f5b-4fab-ac62-e2621ea38fa0.png)

2. Add any information that might help us understand the changes and click ‘Create pull request’
 
![9](https://user-images.githubusercontent.com/12089633/235486857-2ace583f-a56b-467d-9c61-0f3de19fe81b.png)

3. Let us know on Discord that the pull request is there!

From there, we might post questions or have requests for changes before we accept the pull request. The discussion can happen on the Pull Request site. If there are changes to make, you can continue to commit changes and push them up to that branch and the changes will be added to the request. No need to make a new pull request.

Let us know if that works for you or if there are any problems!

-Created by Deviant Dev et al.
-Edited by headphonetaco et al.