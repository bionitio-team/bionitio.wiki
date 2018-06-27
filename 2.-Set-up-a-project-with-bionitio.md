Bionitio provides a template for writing a new bioinformatics tool.

In this example, the `$` is the command prompt. This means you should type the text after the `$`. 

## 1. Choose a language

* There are currently 12 languages available for setting up a bionitio project. 
* Choose one of c, clojure, cpp, haskell, java, js, perl5, python, r, ruby, or rust.
* In this example, we will use Python. 

## 2. Choose a project name 

* A good name will be informative and, ideally, unique amongst bioinformatics tools. 
* You should not already have a repository in GitHub with this name. 
* In this example, we will call our project "seq-analysis".  

## 3. Choose a license 

* [How to choose a license](https://choosealicense.com/)
* In this project example, we will choose the MIT License. 
* Check the license after it has been created - some licenses require you to manually enter a name and a date. 

## 4. Information needed to run the set-up script

We need:

* programming language; specified with `-l`
* project name; specified with `-n`
* license; specified with `-c`
* your GitHub username; specified with `-g` 

## 5. Run the set-up script

* The set-up script is a file called `bionitio-boot.sh` 
* You can run the script directly from the web, or copy it to your computer and run from there. (Some prefer not to run `curl` for security reasons.)

### Option 1: Run script from the web

* In the terminal (or command-line), navigate into the folder in which you wish to work.
* Type in:
``` 
$ curl -sSf https://raw.githubusercontent.com/bionitio-team/bionitio/master/boot/bionitio-boot.sh \
 | bash -s -- -l python -n seq-analysis -c MIT -g GITHUB-USERNAME
```
* `-l python` = Python
* `-n seq-analysis` = a project (and repository) called seq-analysis
* `-c MIT` = the MIT License
* `-g GITHUB-USERNAME` = put in your real username here
* Enter your GitHub password if prompted

### Option 2:  Copy the script first and then run

* In the terminal (or command-line), navigate into the folder in which you wish to work. 
* Copy the script to your local computer: type in:
```
$ curl https://raw.githubusercontent.com/bionitio-team/bionitio/master/boot/bionitio-boot.sh > bionitio-boot.sh
```
* Run the script on your local computer:
```
$ bash bionitio-boot.sh -l python -n seq-analysis -c MIT -g GITHUB-USERNAME
```
* `-l python` = Python
* `-n seq-analysis` = a project (and repository) called seq-analysis
* `-c MIT` = the MIT License
* `-g GITHUB-USERNAME` = put in your real username here
* Enter your GitHub password if prompted

### Your project is now set up

You will now have a copy of various folders and files that act as a template for a bioinformatics tool:

* `README.md` is the introduction
*  `LICENSE` is a copy of the license you specified
* `setup.py` is 
* the `functional_tests` folder is
* the `seq-analysis` folder is

These files exist locally on your computer, and there is also a copy in your GitHub account. 
* If you make local changes, push to your GitHub repo. 
* If you make changes directly in the GitHub repo, pull into your local copy. 

## 6. Build/install for test purposes

Your project includes a README.md file. 
* In the terminal, type in `less README.md` to display this file. 
* Check the "Installing" section for information specific to the programming language your project is using. 
* In this case, we will install as per the instructions for Python. 

### Create a virtual environment 

* Note: this virtual environment information is only relevant for python.
* We will install using `pip` inside a virtual environment.
* Navigate to the folder in which you want to run your virtual environment.
* Set up a virtual environment called "bionitio_dev":
```
$ python3 -m venv bionitio_dev
```
* Activate this environment:
```
$ source bionitio_dev/bin/activate
```
* Install 
```
$ pip install -U /path/to/bionitio-py
```
* Quitting the shell at the end of your session will deactivate this environment. You will need to `activate` again the next time you want to use the virtual environment. 

### Run the project

Look in the README.md file under "Usage" for how to run this particular language version of a bionitio project. 

For python: 

* Navigate into the bionitio project folder, and the subfolder of the same name. 
* This contains the file `project-name.py`, which is our example is named `seq-analysis.py`
* Run this with the "help" flag, which is `-h`:
```
$ bionitio-py -h
```



## 7. Test your project

run the test file. 
[from virtual env?]

```
./bionitio-py functional_tests/test_data/two_sequence.fasta
```


## 8. Check Travis testing

### What is Travis?

* Travis is a tool that runs particular tests on your program to ensure it works. 
* The tests run every time you push a new change to your project's GitHub repo. 
* Your bioinitio project has been set up with with the files needed to trigger this Travis testing. 
* These files typically include a file called `.travis.yml` and a folder called `.travis`, with information about dependencies required for testing, and the tests themselves. 

### Check that Travis testing is working

* Go to [travis-ci.org](https://travis-ci.org/) and log in
* In the top right, click on your profile picture, select "Profile" from the drop-down menu
* There is a list of all your repositories. If your new bionitio project repo is not listed, click the "Sync account" button at the top right (or: sign out and sign in again).
* Click to tick next to your bionitio project repo. 
* Go to the GitHub repo for your bionitio project. 
* Make a minor change in the README, such as an adding extra space. Click `commit changes`. 
* Go back to your Travis page and click `Travis CI` in the top left.
* This latest push should have triggered a Travis test.
* [What to do if test fails]

## 9. Add to project

* Now we want to edit this project so that it performs a particular bioinformatics task. 
* For example, let's count the number of bases in an input fasta file. [or ?]

### Add to the code 

* Go to your project repo in GitHub and click on the `seq-analysis` folder. 
* We will edit `seq-analysis.py` directly in GitHub. Click on the file name and then click on the pencil icon in the top right. 
* (Alternatively, you can edit this locally (in your terminal) and then push the changes to your repo.)
* [Add some python code to do task X]
 
### Test your new code

* Add test to `seq-analysis_test.py`
* run test

## 10. Make available to others

[1. person git clones your project?]
[2. person installs project dependencies from info in the README?]


* use pip to install, not the virtual env. 


Into the global package database for all users:
```
$ pip install -U /path/to/bionitio-py
```

or

Into the user package database (for the current user only):
```
$ pip install -U --user /path/to/bionitio-py
```
