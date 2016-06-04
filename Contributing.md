# Forking
You only have to do this once.    
Fork the repository by clicking on the fork button on the repo page.    
The forked repo will now be at `https://github.com/<your_username>/improcpy`.    
Clone this for working on the project.

# Syncing it with the original repo
First, let the clone know where the original code is

    git remote add original https://github.com/ranveeraggarwal/improcpy.git
    git fetch original

Track original `development` through `original-development`. Do

    git branch original-development --track original/development

Next, switch to this branch

    git checkout original-development
    git pull

To get all the code from the original `development` branch.

# Creating a new branch
While in the `original-development` branch, create your own `development` branch

    git branch my-development

Then

    git checkout my-development

# Pushing in the new branch
Once you feel you need to push to Github do

    git add -A

You can also add individual files (recommended). Next

    git commit -m "Your commit message"
    git push origin my-development

Your code is now pushed to the `my-development` branch of your repository

# Update your branch with the latest changes in ranveeraggarwal/development

    git checkout original-development
    git pull
    git checkout my-development
    git merge original-development

# Sending updates from your branch to ranveeraggarwal/development
For this, simply press the `New Pull Request` button on your github repo.

For any queries, contact @ranveeraggarwal.

Courtesy [Eleftherios Garyfallidis](http://garyfallidis.github.io/how-to-contribute-to-diffusion-imaging-in-python.html#id8).