**Description:** Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

# Mac

*instruction link:*
* *http://git-scm.com/download/mac*
* *https://help.github.com/articles/set-up-git/#platform-mac*

Download and install the latest version of Git.
On your computer, open the Terminal application.
Tell Git your name so your commits will be properly labeled. Type everything after the ```$``` here:

```git config --global user.name **"YOUR NAME"**```

Tell Git the email address that will be associated with your Git commits. The email you specify should be the same one found in your email settings. To keep your email address hidden, see "Keeping your email address private".

```git config --global user.email **"YOUR EMAIL ADDRESS"**```

from inside our activated virtual environment (*project-workspace*), pull down code from github with the following terminal commands:

```
git init
git remote add origin https://github.com/TheBigTeam/hamath-workspace
git pull origin master
```
**You will get two projects:**
* *hamath*: is the class project
* *mysite-example*: is django sample website described here: https://docs.djangoproject.com/en/1.9/intro/tutorial01/


***

***


# Windows

*instruction link: https://help.github.com/articles/set-up-git/#platform-windows*

Download and install the latest version of GitHub Desktop. This will automatically install Git and keep it up-to-date for you.
On your computer, open the Git Shell application.
Tell Git your name so your commits will be properly labeled. Type everything after the $ here:

```git config --global user.name **"YOUR NAME"**```

Tell Git the email address that will be associated with your Git commits. The email you specify should be the same one found in your email settings. To keep your email address hidden, see "Keeping your email address private".

```git config --global user.email **"YOUR EMAIL ADDRESS"**```

from inside our activated virtual environment (*project-workspace*), pull down code from github with the following terminal commands:

```
git init
git remote add origin https://github.com/TheBigTeam/hamath-workspace
git pull origin master
```
**You will get two projects:**
* *hamath*: is the class project
* *mysite-example*: is django sample website described here: https://docs.djangoproject.com/en/1.9/intro/tutorial01/

![Git Cheatsheet](https://commons.lbl.gov/download/attachments/91948541/git_developer_cheatsheet.png?version=1&modificationDate=1367518484965&api=v2)

![Command Line Cheatsheet](https://www.git-tower.com/blog/content/posts/32-command-line-cheat-sheet/command-line-cheat-sheet-large01.png)