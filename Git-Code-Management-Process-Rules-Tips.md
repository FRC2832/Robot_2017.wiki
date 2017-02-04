Git Code Management Process/Rules/Tips

Eclipe Neon with the Windows install put programs into everyone's User folder, which has caused numerous issues with code and library conflicts.

HEre are some tips:
* Only push files you change
* Pull before you push
* Limit what you pull?  How?

Editing and Committing and Pushing

The repository branch [master] should now appear in Git Repositories. What you will edit is the "Working Tree", which you can theoretically store anywhere on your computer. However, it is much easier to use the Package Explorer tab to edit, because it allows you to create new classes and such, although you certainly can not use Package Explorer if you wish.

When you have finished your edits (and tested successfully!), you need to do three things eventually: commit, pull/fetch and push. Commit saves changes to your local version of the repository. A "Fetch" or "Pull", available from the Right-Click menu in Git Repositories over the highest-level file, updates the local copy with any new changes in the online version before you try to save yours, in case there are conflicts. It should make you fetch before committing, but it is still good practice to do it yourself. Pushing then syncs the local changes into GitHub.