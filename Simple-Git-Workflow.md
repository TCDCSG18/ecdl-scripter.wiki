The following is a simple example of how to contribute code to the project:

So you've cloned the repo and you don't know what branch you're on.

To find out we can run
```bash
git status
```
And we'll see something like:
```
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean

```

We'll probably see that we're on master. We don't do work on master, we checkout into our own branch first before any changes are made. This can be done by running:
```bash
git checkout -b "yourBranchName"
```
There are many branch naming conventions however for simplicity let's stick to `"USERNAME/TITLE"`

You're now free to add features, fix bugs, etc.

Let's say that you changed the repo's readme with something like `echo "This is a change to the readme" >> README.md`, great.

Once you're done your work you'll need to stage your changes for commit, this can be done by "adding" the files you have changed:
```bash
git add README.md
```
Now that these changes are staged you can commit them:
```bash
git commit -m "updated readme"
```

Now that your changes are committed you can push them up to a branch on the remote github repo:
```bash
git push origin USERNAME/TITLE
```

Sweet, now your changes are up on github, you can open a pull request for the team to review.
