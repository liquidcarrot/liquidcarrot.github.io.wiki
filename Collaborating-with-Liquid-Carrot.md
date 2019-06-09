Hello prospective carrot! 👋

Thanks for considering collaborating with us in making Carrot the best JavaScript library for AI in the world 🌍

To help you get started we've curated a list of guides and steps to follow. Please take some time to read them and feel free to reach out with any questions you might have: people@liquidcarrot.io


## Keeping changes synced with upstream
> 💡 **Why it's useful**
>
> If you add changes without syncing from upstream first you run into the risk of having conflicting changes with other contributors! Once you make changes, you usually want to send them back "upstream" to the official repository so that everyone pulling from it is working with the same code.
>
> 📌 **More info**
>
> Your local repository has a reference to `origin` i.e. your fork of the original code on GitHub and `upstream` refers to the original repository itself.

![The pull-request flow](https://github.com/liquidcarrot/liquidcarrot.github.io/blob/master/wiki/pull-request-illustration.png)

<p align="center">
The pull request flow
</p>

### Follow these steps to stay synced

❗ Do this at the beginning of each session

1. Grab new changes from upstream by copying this into your terminal

   `git pull upstream`

2. Fix any merge conflicts
   
   When you have a merge conflict your terminal will display a message something like the following:

   ```
   $ git status
   On branch master
   You have unmerged paths.
   (fix conflicts and run "git commit")
   (use "git merge --abort" to abort the merge)

   Unmerged paths:
   (use "git add <file>..." to mark resolution)

   both modified:   merge.txt
   ```

   To resolve it manually enter the files listed and find the areas that look like this:

   ```
   $ cat merge.txt
   <<<<<<< HEAD
   this is some content to mess with
   content to append
   =======
   totally different content to merge later
   >>>>>>> new_branch_to_merge_later
   ``` 
   <p align="center">You can think of " ======= " line as the center of a conflict</p>


   Make the changes that you want

    ```
   $ cat merge.txt
   content to append
   totally different content to merge later
   ``` 
   <p align="center">Manually merged with parts of each</p>

   Commit the results

   `git commit -m "merged and resolved the conflict in merge.txt"`

3. Add your changes to the local copy

4. Push the changes from your local copy to your fork

   `git push origin`

5. Once you've solved an issue or added a feature, open a pull request

## How to open a pull-request
> 💡 **Why it's useful**
>
> Pull requests get your changes into the official repository. Doing this often minimizes the risk of conflicting code and allows for feedback on your work!
>
> 📌 **More info**
>
> Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch. [source](https://help.github.com/en/articles/about-pull-requests)