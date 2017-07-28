Welcome to the zworkflow wiki!

# **GitHub Flow**

## Remote Branch:
### **Shared branch:**
- Master (Production version merged only from test branch in case of a new release)
- Test   (Test version merged only from developer branch)
### **Personal branch:**
- svil-sandro (single developer branch)
- svil-marco (single developer branch)

***

## Local Branch:
- svil-sandro (Sandro's developments) 
- svil-marco (Marco's developments)
- test (created only for testing purpose)
- master (created only for testing purpose)

## **GitFlow rules for push and merge**

### **PUSH** 
### Synchronize changes from local branch to remote branch
- From local developer branch to origin developer branch: Stage all file / comment / commit and push

- From local/svil-sandro    **PUSH**   to origin/svil-sandro
- From local/svil-marco     **PUSH**   to origin/svil-marco

***
### **MERGE** 
### Merge changes from remote branch to remote branch
- Open GitHub web/desktop: create a pull request and merge from origin developer branch to origin/test and then from origin/test to origin/master.

- origin/test (base) **MERGE** From origin/svil-sandro    
- origin/test (base) **MERGE** From origin/svil-marco 

- Resolve conflicts if appens, from GitHub editor (simple conflicts) or GitHube desktop (complex conflicts).
[Resolving conflicts](https://help.github.com/articles/resolving-a-merge-conflict-on-github/)
- After a merge from developer branch to origin/test **RESET** your local developer branch from origin/test and push to remote developer branch.

In case of new release: 
- origin/master (base) **MERGE** from origin/test

***

## Reset local branch to match remote branch
- From SapWebIde select the local/branch to reset, fetch, reset, select remote branch, select Hard reset.

***

## **Restrictions**

- Never push or merge directly from local to origin/test or origin master.
- Merging origin/master ONLY from origin/test and ONLY AFTER having tested positively the origin/test branch.

***
## Guides
- [GitHub on SapWebIde Guide](https://help.hana.ondemand.com/webide/frameset.htm?4eddb4cfc29946f6b059306cbdfcb392.html)