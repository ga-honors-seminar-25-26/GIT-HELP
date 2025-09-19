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

### To commit

```
git commit -m "message"
```
or
```
git commit -m 'message'
```

Your most up-to-date version of your code is now saved on your local repository. It is good practice to make periodical commits whenever a section of your code is in working order or to save your unfinished work before closing out the application.

## Sending your changes to the remote repo
Great! All of your changes have been made on your local machine, now it's time to push them out to the remote repo (github).

### git pull
Before we push our local changes to the remote repo, we must ensure that our local repo is up-to-date with all of the saved changes remotely. (i.e. if anything has been pushed to Github by another user, we have to download that to our computer prior to uploading more information)
```
git pull
```

### Merge Conflicts
Occasionally you may get a message indicating there was an issue with pulling any new files and these conflicts must be "resolved". This means that a file in the remote repo matches a file name in your local repo, but the content inside doesn't. Sometimes git is able to automatically merge the two, but sometimes it is too complicated. We will talk about this later in the year.

### git push
Once you have successfully pulled from the remote repo and resolved any merge conflicts, push your work to the remote repo!
```
git push
```

Yay!!!! You did it!

## tldr;
For those of you who are not "reading allat"
```
git add [file]
```
```
git status
```
```
git commit -m 'message'
```
```
git pull
```
```
git push
```