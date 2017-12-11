

# Xmipp releases management


## Setting the version number

Xmipp version number (for example, "3.1" appears in different files across the source code. You can change the number in all of them easily with the set_xmipp_version.sh script
## Release branches policy

The new branch release should be handled carefully when release deadline is near. Ideally, only bug fixes should be commited to that branch.

New features can be added to the master branch.
### Example: preparing the 3.1 release

Until 3.1 release is tagged (his state is frozen), master and 3.1 branches will coexist and everyone must deal with both. Some of the changes (3.1 bug fixing) will be only for 3.1, and some of them will be new features for 3.2 future release. This is a brief guide to how to push changes to our repository without destroying Kino's timetable:
#### Option 1: I've seen a bug in Xmipp and I want it solved for 3.1 version

 __Step 1:__ Ask Josemi whether that is really a 3.1 bug or a new feature. If yes continue with Step 2.

 __Step 2:__ Write your changes in 3.1 branch.

 __Step 3:__ Commit them to your local 3.1 branch.

 __Step 4:__ Push them to remote repository.

 __Step 5:__ Merge your local 3.1 with your local master

 __Step 6:__ Push master
---
> ALARM: I fixed the bug on master (without committing them), what can I do now?

 __Substep 1:__ git stash your changes, move to 3.1 and unstash them


```

$ git  stash
$ git checkout 3.1
$ git stash pop


```

 __Substep 2:__ commit your changes and push them
---
> ALARM: I fixed the bug on master (committing them but not pushing them), what can I do?

 __Substep 1:__ git cherry-pick your changes from master to 3.1


```

$ git  log


```

Note your commit hash


```

$ git  checkout 3.1
$ git cherry-pick <your_commit(s)_hash(s)>


```

 __Substep 2:__ push your changes
#### Option 2: I want to add a new feature in Xmipp

 __Step 1:__ Don't touch 3.1 at all. Work on master branch.
---
> ALARM: I committed (without pushing) a new feature on 3.1. What can I do?

 __Substep 1:__ git cherry-pick your commits from 3.1 to master


```

$ git log


```

Note your commit(s) hash(s) and the last commit before your changes


```

$ git checkout master
$ git cherry-pick <your_commit(s)_hash(s)>


```

 __Substep 2:__ reset your 3.1 branch state


```

$ git checkout 3.1
$ git reset --hard <commit_before_your_changes_hash>


```
---
> ALARM: I pushed a new feature on 3.1. What can I do? Do I deserve suicide? (yes)

 __Substep 1:__ git cherry-pick your commits from 3.1 to master


```

$ git log


```

Note your commit(s) hash(s)


```

$ git checkout master
$ git cherry-pick <your_commit(s)_hash(s)>


```

 __Substep 2:__ revert your mess in the 3.1 branch


```

$ git revert <older_commit_hash>^..<newer_commit_hash>


```

(where older_commit_hash and newer_commit_hash are the first and last commits of the range of commits you want to destroy). In case of a single commit, just git revert <commit_to_destroy_hash>

&#1604;&#1591;&#1601;&#1575; &#1608;&#1581;&#1740;&#1583;&#1548; &#1576;&#1585;&#1585;&#1587;&#1740; &#1605;&#1585;&#1578;&#1705;&#1576; &#1582;&#1608;&#1583; &#1585;&#1575; !!!!!!!!!!!!

-- [[Main.JesusCuenca]] - 2013-10-18
