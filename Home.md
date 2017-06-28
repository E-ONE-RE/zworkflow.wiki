Welcome to the zworkflow wiki!

# **GitHub Flow**

## Remote Branch:
- Master
- Test
- svil-sandro
- svil-marco

## Local Branch:
- svil-sandro (Sandro's developments) 
- svil-marco (Marco's developments)
- test (only for testing)
- master (only for testing)

## **GitFlow rules for push and merge**

### **PUSH** 
### Synchronize changes from local branch to remote branch
- From local to origin: Stage all file / comment / commit and push

- From local/svil-sandro    **PUSH**   to origin/svil-sandro
- From local/svil-marco     **PUSH**   to origin/svil-marco

***
### **MERGE** 
### Merge changes from remote branch
- Open GitHub web/desktop: create a pull request and merge

- From origin/svil-sandro   **MERGE**  to origin/test (base)
- From origin/svil-marco    **MERGE**  to origin/test (base)

- Resolve conflicts if appens, from GitHub editor (simple conflicts) or GitHube desktop (complex conflicts)

- From origin/test          **MERGE**  to origin/master (base)


***

## **Restrictions**

- Never push or merge directly from local to origin/test or origin master

***

[GitHub on SapWebIde Guide](https://help.hana.ondemand.com/webide/frameset.htm?4eddb4cfc29946f6b059306cbdfcb392.html)