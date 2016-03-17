[What is "origin" in Git? - Stack Overflow](http://stackoverflow.com/questions/9529497/what-is-origin-in-git)

The push command tells Git where to put our commits when we're ready, and boy we're ready. So let's push our local changes to our origin repo (on GitHub).
The name of our remote is **origin** and the default local branch name is **master**. The **-u** tells Git to remember the parameters, so that next time we can simply run **git push** and Git will know what to do. Go ahead and push it!

When you start to get the hang of git you can do some really cool things with hooks when you push.
For example, you can upload directly to a webserver whenever you push to your master remote instead of having to upload your site with an ftp client. Check out Customizing Git - Git Hooks for more information.

[Git - Git Hooks](http://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)

The HEAD is a pointer that holds your position within all your different commits. By default HEAD points to your most recent commit, so it can be used as a quick way to reference that commit without having to look up the SHA.
We want the diff of our most recent commit, which we can refer to using the HEAD pointer.

```git diff HEAD```

```git add octofamily/octodog.txt```

You can unstage files by using the git reset command. Go ahead and remove octofamily/octodog.txt.

```git reset octofamily/octodog.txt```

[15. Отмена проиндексированных изменений (перед коммитом)](http://githowto.com/ru/undoing_staged_changes?ref=driverlayer.com%2Fweb)

```git checkout -- octocat.txt```

Create branch:

```git branch clean_up```

Switch branch:

```git checkout clean_up```

If you happen to delete a file without using 'git rm' you'll find that you still have to 'git rm' the deleted files from the working tree. You can save this step by using the '-a' option on 'git commit', which auto removes deleted files with the commit.

```git commit -am "Delete stuff"```

[Using pull requests - User Documentation](https://help.github.com/articles/using-pull-requests/)

[Git - git-merge Documentation](http://git-scm.com/docs/git-merge#_how_conflicts_are_presented)

Delete branch:

```git branch -d clean_up```

What if you have been working on a feature branch and you decide you really don't want this feature anymore? You might decide to delete the branch since you're scrapping the idea. You'll notice that git branch -d bad_feature doesn't work. This is because -d won't let you delete something that hasn't been merged.

You can either add the --force (-f) option or use -D which combines -d -f together into one command.

[git - Easy way pull latest of all submodules - Stack Overflow](http://stackoverflow.com/questions/1030169/easy-way-pull-latest-of-all-submodules/1032653#1032653)

[Code School - Git Real](http://gitreal.codeschool.com/levels/1)

```
Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.
```

[How to `git clone` including submodules? - Stack Overflow](http://stackoverflow.com/questions/3796927/how-to-git-clone-including-submodules)

```bash
git clone --recursive git://github.com/foo/bar.git
cd bar
```


[git - Easy way pull latest of all submodules - Stack Overflow](http://stackoverflow.com/questions/1030169/easy-way-pull-latest-of-all-submodules/1032653#1032653)

```
git submodule foreach git pull origin master
```