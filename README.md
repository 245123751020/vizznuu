# Program 25 - Jenkins Java job - remote build trigger

## Task
Create a Jenkins job for executing a Java program in Git - using a trigger, build the job remotely.

## Files in this folder
- `Hello.java`

## Detailed Steps & Commands

### Prerequisites
- Git + GitHub repo
- Jenkins running
- JDK on the Jenkins machine

### Push the code to GitHub
```
git init
git add .
git commit -m "Program 25 - Java"
git branch -M main
git remote add origin <YOUR_GIT_REPO_URL>
git push -u origin main
```
- `git init` - create a new local repository.
- `git add .` - stage all files for commit.
- `git commit -m "..."` - save a snapshot with a message.
- `git remote add origin <YOUR_GIT_REPO_URL>` - link the local repo to your GitHub repo.
- `git push -u origin main` - upload the commits to GitHub.

### Create the job with a remote build trigger
1. **New Item** -> **Freestyle project** -> **OK**.
2. **Source Code Management** -> **Git** -> your repository URL.
3. **Build Triggers** -> tick **Trigger builds remotely (e.g., from scripts)** and set Authentication Token to `MYTOKEN`.
4. **Build Steps -> Execute shell**:
```
javac Hello.java
java Hello
```
5. **Save**.

### Trigger the build remotely
```
curl "http://<JENKINS_URL>/job/<JOB_NAME>/build?token=MYTOKEN"
```
- Replace `<JENKINS_URL>` and `<JOB_NAME>`. If CSRF protection is on, you may also need a crumb or an API token for authentication.


## Quick Command Reference

```
# 1. Push Hello.java to GitHub.
# 2. Jenkins -> New Item -> Freestyle project.
# 3. Source Code Management -> Git -> your repo URL.
# 4. Build Triggers -> tick "Trigger builds remotely (e.g., from scripts)".
#       Authentication Token : MYTOKEN
# 5. Build Steps -> Execute shell:
javac Hello.java
java Hello
# 6. Save. Trigger the build remotely with curl:
curl "http://<JENKINS_URL>/job/<JOB_NAME>/build?token=MYTOKEN"
```
# vizznuu
