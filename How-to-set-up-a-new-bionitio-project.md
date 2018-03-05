* Welcome to the bionitio wiki!
* Bionitio provides a template for writing a new bioinformatics tool.

## 1. Choose a language

* There are currently 12 languages available for setting up a bionitio project. 
* Choose one of c, clojure, cpp, haskell, java, js, perl5, python, r, ruby, or rust.
* In this example, we will use Python. 

## 2. Choose a project name 

* A good name will be informative and, ideally, unique amongst bioinformatics tools. 
* You should not already have a repository in GitHub with this name. 
* In this example, we will call our project "seq-thing" [Give it a name in relation to what it will do - to be decided]

## 3. Choose a license 

* [How to choose a license]
* [link to licence options]
* In this project example, we will choose the MIT License. 

## 4. Information needed to run the set-up script

We need:

* programming language; specified with `-l`
* project name; specified with `-n`
* license; specified with `-c`
* your GitHub username; specified with `-g` 

## 5. Run the set-up script

* The set-up script is a file called `bionitio-boot.sh` 
* You can run the script directly from the web, or copy it to your computer and run from there. (Some prefer not to run `curl` for security reasons.)

### a. Run script from the web

* In the terminal (or command-line), navigate into the folder in which you wish to work.
* Type in:
``` 
curl -sSf https://raw.githubusercontent.com/bionitio-team/bionitio/master/boot/bionitio-boot.sh \
 | bash -s -- -l python -n seq-thing -c MIT -g GITHUB-USERNAME
```
* `-l python` = Python
* `-n seq-thing` = a project (and repository) called seq-thing
* `-c MIT` = the MIT License
* `-g GITHUB-USERNAME` = put in your real username here
* Enter your GitHub password if prompted

### b. Or, copy the script first and then run

* In the terminal (or command-line), navigate into the folder in which you wish to work. 
* Copy the script to your local computer: type in:
```
curl https://raw.githubusercontent.com/bionitio-team/bionitio/master/boot/bionitio-boot.sh > bionitio-boot.sh
```
* Run the script on your local computer:
```
bash bionitio-boot.sh -l python -n seq-thing -c MIT -g GITHUB-USERNAME
```
* `-l python` = Python
* `-n seq-thing` = a project (and repository) called seq-thing
* `-c MIT` = the MIT License
* `-g GITHUB-USERNAME` = put in your real username here
* Enter your GitHub password if prompted

## 6. Build/install for test purposes

e.g. run locally in virtual env. 

## 7. Test your project

test file. 

## 8. Check GitHub setup



## 9. Check Travis testing

* go to your Travis page
* profile
* see the new repo (if not, click the sync button or sign out/in)
* click to tick
* make another change in the readme, git add commit push
* does travis work?
* go to the main travis page (click in top left)
* look in list of repos - this latest push should have triggered travis test


## 10. Add to project

add features to project 

## 11. Make available to others

* they can install (or ask system admin to ) etc. 
* just use pip to install, not the virtual env. 

