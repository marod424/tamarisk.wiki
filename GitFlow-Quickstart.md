## GitFlow
Gitflow is a workflow that helps developers collaborate a seamless software development experience. 
* In this quickstart, we will be borrowing from Gitflow but not following it completely
* If you are interested in the finer details, you can read about Gitflow [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow#:~:text=The%20overall%20flow%20of%20Gitflow,merged%20into%20the%20develop%20branch).

### Our Git workflow

1. Create a local branch that identifies you as the developer (e.g. mrodriguez)
    * `git branch <branch>` where `<branch>` is the branch name of your choosing (note: this will checkout your new branch)
    * [Managing branches](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/managing-branches) in GitHub Desktop

2. Push the local branch to track a like named remote branch
    * `git push -u origin <remote-branch>` where `<remote-branch>` is the branch name on the server (good practice to choose the same name as your local branch name)