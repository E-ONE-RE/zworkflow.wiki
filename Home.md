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
- test (only for testing)
- master (only for testing)

## **GitFlow rules for push and merge**

### **PUSH** 
### Synchronize changes from local branch to remote branch
- From local developer branch to origin developer branch: Stage all file / comment / commit and push

- From local/svil-sandro    **PUSH**   to origin/svil-sandro
- From local/svil-marco     **PUSH**   to origin/svil-marco

***
### **MERGE** 
### Merge changes from remote branch
- Open GitHub web/desktop: create a pull request and merge from origin developer branch to origin/test and then from origin/test to origin/master.

- From origin/svil-sandro   **MERGE**  to origin/test (base)
- From origin/svil-marco    **MERGE**  to origin/test (base)

- Resolve conflicts if appens, from GitHub editor (simple conflicts) or GitHube desktop (complex conflicts).
[Resolving conflicts](https://help.github.com/articles/resolving-a-merge-conflict-on-github/)

- From origin/test          **MERGE**  to origin/master (base)


***

## **Restrictions**

**- Never push or merge directly from local to origin/test or origin master.**
**- Merging origin/master ONLY from origin/test and ONLY AFTER having tested positively the origin/test branch.**

***
# Guides
- [GitHub on SapWebIde Guide](https://help.hana.ondemand.com/webide/frameset.htm?4eddb4cfc29946f6b059306cbdfcb392.html)