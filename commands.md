mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ ls
data  requirements.txt  train.py  utils.py
mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ python3 -m venv .venv

mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ 
mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ source .venv/bin/activate
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint:   git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint:   git branch -m <name>
Initialized empty Git repository in /mnt/d/wine-prediction-model/.git/
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        data/
        requirements.txt
        train.py
        utils.py

nothing added to commit but untracked files present (use "git add" to track)
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ git add train.py utils.py requirements.txt 
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ git commit -m "first ml model"
[master (root-commit) cc22cd6] first ml model
 3 files changed, 98 insertions(+)
 create mode 100644 requirements.txt
 create mode 100644 train.py
 create mode 100644 utils.py
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ git branch -M main
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ git remote add origin https://github.com/mir-owahed/ml-model-demo-wine-prediction.git
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ git push -u origin main
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 6 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 1.67 KiB | 71.00 KiB/s, done.
Total 5 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/mir-owahed/ml-model-demo-wine-prediction.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ python3 -m pip install dvc


(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ ls -la
total 4
drwxrwxrwx 1 mir mir  512 Feb 17 09:37 .
drwxrwxrwx 1 mir mir  512 Feb 17 09:26 ..
drwxrwxrwx 1 mir mir  512 Feb 17 09:50 .git
-rwxrwxrwx 1 mir mir  116 Feb 17 09:38 .gitignore
drwxrwxrwx 1 mir mir  512 Feb 17 09:33 .venv
drwxrwxrwx 1 mir mir  512 Feb 17 09:27 data
-rwxrwxrwx 1 mir mir   39 Feb 17 09:30 requirements.txt
-rwxrwxrwx 1 mir mir 3170 Feb 17 09:29 train.py
-rwxrwxrwx 1 mir mir  403 Feb 17 09:30 utils.py
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ dvc init
Initialized DVC repository.

(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ dvc add data/grouped_output.csv 
100% Adding...|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████|1/1 [00:00,  1.82file/s]
                                                                                                                                                                              
To track the changes with git, run:

        git add data/.gitignore data/grouped_output.csv.dvc

To enable auto staging, run:

        dvc config core.autostage true
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ ls data/
grouped_output.csv  grouped_output.csv.dvc
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ cat data/grouped_output.csv.dvc 
outs:
- md5: b303decce68ac9efebd4dbf3e93ee50f
  size: 36224
  isexec: true
  hash: md5
  path: grouped_output.csv


(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ vim data/grouped_output.csv
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ dvc add data/grouped_output.csv
100% Adding...|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████|1/1 [00:00,  3.32file/s]
                                                                                                                                                                              
To track the changes with git, run:

        git add data/grouped_output.csv.dvc

To enable auto staging, run:

        dvc config core.autostage true
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ cat data/grouped_output.csv.dvc 
outs:
- md5: 9d2ba1015032cef9ef3d37a2d1a28566
  size: 36612
  isexec: true
  hash: md5
  path: grouped_output.csv
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ ls -la
total 8
drwxrwxrwx 1 mir mir  512 Feb 17 10:20 .
drwxrwxrwx 1 mir mir  512 Feb 17 09:26 ..
drwxrwxrwx 1 mir mir  512 Feb 17 10:13 .dvc
-rwxrwxrwx 1 mir mir  139 Feb 17 10:11 .dvcignore
drwxrwxrwx 1 mir mir  512 Feb 17 10:11 .git
-rwxrwxrwx 1 mir mir  116 Feb 17 09:38 .gitignore
drwxrwxrwx 1 mir mir  512 Feb 17 09:33 .venv
-rwxrwxrwx 1 mir mir 4216 Feb 17 10:22 commands.md
drwxrwxrwx 1 mir mir  512 Feb 17 10:26 data
-rwxrwxrwx 1 mir mir   39 Feb 17 09:30 requirements.txt
-rwxrwxrwx 1 mir mir 3170 Feb 17 09:29 train.py
-rwxrwxrwx 1 mir mir  403 Feb 17 09:30 utils.py
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ cat .dvc/
.gitignore  cache/      config      tmp/        
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ cat .dvc/config 
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ git add data/grouped_output.csv.dvc 
(.venv) mir@DESKTOP-JASRD4A:/mnt/d/wine-prediction-model$ git add commands.md 


