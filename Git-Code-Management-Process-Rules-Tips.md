#Git Code Management Process/Rules/Tips

Eclipse Neon with the Windows install ends up under everyone's User folder, which has caused numerous issues with code and library conflicts.

Here are some possible tips I've heard
* Only push files you change
* Limit what you pull?  How?

We've always said "Pull before you push" but that hasn't been sufficient so far this year.

Mr. Carmain changes on Feb 3: I'm going to try to push an update also that will remove the class/jar build object from Git (to help mitigate all the git pull issues we have been having).  Which this change, we might have to get better at restarting Eclipse after pulling the code (Eclipse autopulls your jars from the WpiLib folder into your project folders on Eclipse initialization)

Editing and Committing and Pushing

The repository branch [master] should now appear in Git Repositories. What you will edit is the "Working Tree", which you can theoretically store anywhere on your computer. However, it is much easier to use the Package Explorer tab to edit, because it allows you to create new classes and such, although you certainly can not use Package Explorer if you wish.

When you have finished your edits (and tested successfully!), you need to do three things eventually: commit, pull/fetch and push. Commit saves changes to your local version of the repository. A "Fetch" or "Pull", available from the Right-Click menu in Git Repositories over the highest-level file, updates the local copy with any new changes in the online version before you try to save yours, in case there are conflicts. It should make you fetch before committing, but it is still good practice to do it yourself. Pushing then syncs the local changes into GitHub.