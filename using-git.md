# USING GIT

You've set up a repository on your local machine, great! Let's learn how to push/pull files from your local machine to Github (and vice versa)

> ⚠️ Careful!
> Be sure to check that your working path in the terminal matches the location of your new repo!

### SET YOUR DEFAULT BRANCH
By default, git has historically named the default branch "master", but Github uses "main". Copy & paste the following command in your terminal 
```
git config --global init.defaultBranch main
```

#### Set your name and email
You may be required to let Github know who you are. Use the following commands to set your name & email associated with your Github account

```
git config --global user.name "Your Name"
```
```
git config --global user.email "your_email@whatever.com"
```
## Working in your local repo
### Staging files for commit
You've now made a new file (.txt, .java, etc.), folder, image, (or any other type of document) within your local repo. We first have to "add" these changes to be "staged" for "commit" (put the file in a place to later be able to send it to Github).

To check the current status of all files in the repo to be staged:
```
git status
```
To add a modified file to the stage:
```
git add [name of file with extension]
```
If ALL files in the repo should be staged, the following command stages them in one go:
```
git add .
````
If you want to ensure the files were properly staged, you may enter another ```git status``` in the terminal.

### Committing files to your local repo
When committing changes on your local machine, you should also include a meaningful message alongside it.

#### Rule of thumb
Your git commit message should be able to complete the following sentence:

> If applied, this commit will *[your subject line here]*

e.g. if you made a new file called ```HelloWorld.java``` a meaningful message could be: create HelloWorld.java
if you then make changes in the file, such as a new method called ```helloworld()``` a meaningful commit message could be: add helloworld() method to print hello world!

```
git commit -m "message"
```

## Pushing your changes to the remote repo
