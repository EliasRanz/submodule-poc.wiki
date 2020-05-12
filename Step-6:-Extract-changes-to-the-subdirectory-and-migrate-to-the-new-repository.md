Ok so this is where things start to heat up a bit. We currently should have 2 repositories that are managed by 1 parent. However, they're independent and aren't actually linked at all. So let's rectify that situation.

Time to extract our changes that we made in the `foo` directory and put them in our new git repository.

_Note: the following git command should be executed in your parent git repository since this has the history of all thee changes. We'll `popd` or `cd ..` to get back to our parent directory._

```shell
$ popd
~/git/submodule-poc # <source directory>

$ git subtree split --prefix=foo --branch=foo-only
Created branch 'foo-only'
6a1fd88aa937fb2297b23028ea565e987411e5e7

$ git branch -v
  foo-only 6a1fd88 Adding foo as an example directory that existed with some history.
* master   d98eedf Adding foo as an example directory that existed with some history.

$ git log foo-only
commit 6a1fd88aa937fb2297b23028ea565e987411e5e7 (foo-only)
Author: Elias Ranz-Schleifer <elias.ranz-schleifer@coxautoinc.com>
Date:   Thu Jan 23 04:48:57 2020 -0500

    Adding foo as an example directory that existed with some history.
```

**Hold up... what did we just do?**

We used a `git subtree` command which allows us to inspect the history for a given structure. We specifically care about the `foo` directory so we're filtering it down to that directory. The result of that will get applied to a branch new branch called `foo-only`. If you look at the log of the `foo-only` branch you'll see that the only commit is the one that we pushed for the creation fo the `foo` directory and `empty.txt` file. If you had more commits on that directory, you'd expect to see more commits in your log statement.


**Ok... let's proceed**

Now that we have a branch that contains the changes we want we're well on our way to setting up this `git submodule`. Let's get back into the submodule and really take this to the next level.

```shell
$ pushd foo
~/git/submodule-poc/foo ~/git/submodule-poc # <target directory> <source directory>

$ popd
~/git/submodule-poc # <source directory>

$ git rm -rf ./foo
rm 'foo/empty.txt'

$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	deleted:    foo/empty.txt

$ ls
README.md	foo

$ pushd foo
~/git/submodule-poc/foo ~/git/submodule-poc # <target directory> <source directory>

$ git pull ../ foo-only
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0)
Unpacking objects: 100% (3/3), done.
From ..
 * branch            foo-only   -> FETCH_HEAD

$ git push -u origin master
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 263 bytes | 263.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To github.com:EliasRanz/submodule-poc-submodule.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
```

**Wow that was a lot of commands**

Ok let's take a step back now that we just did a lot. Let's break it down shall we...

* `git rm -rf` - while yes this command does look scary because of the fact that we're forcing a recursive removal of contents, it's not actually that bad... This is simply telling git to forget about the changes to the `foo` directory since we're handling it in a separate git repository. We're representing this by doing a `git status` and then checking the contents of the folder to make sure we didn't hard delete them.
* `git pull ../ foo-only` - this is effectively taking the contents of the `foo-only` branch from the parent folder and merging it into our new git repository.

These are the more complex commands. Once we have the changes that we care about we're pushing them to the remote repository... Now if you take a look at the Github repo you created for your submodule you'll see the contents inside the `foo` directory, in our scenario it was only `empty.txt`. You should also see the history on that folder.

![image](https://user-images.githubusercontent.com/1493142/72978023-a70f9000-3da3-11ea-940a-4607a3bf4aaf.png)

