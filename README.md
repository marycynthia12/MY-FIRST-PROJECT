Git Workflow Documentation
Project Overview
Step-by-Step Commands and outputs

1. Navigate to the projects folder 
   - Command: cd ~/projects 
   - Purpose: Changed the current directory to projects in the home directory.
   - Output: No output; terminal path updates.
2. Initialize Git repository
   - Command: git init 
   - Purpose: Createed a new Git repository in the current directory.
   - Output: Initialized empty Git repository in /home/user/projects/.git/
3. Stage all files for commit
   - Command: git add .  
   - Purpose: Added all files to the staging area.
4. check the current state of your Git repository.
   - Command: git status  
   - Purpose: checked what is happening in my repository right now
   - Output: On branch master
     no changes added to commit
     (use "git rm --cached<file>---" to unstage)
     new file: about-me.txt
     new file week2/hello-copy.txt
5. Commit files to repository  
   - Command: git commit -m "Initial commit"  
   - Purpose: Created the first commit with a message.
   -  Output: [master (root-commit) 4895896] Initial commit
      2 files changed, 1 insertions(+)
      create mode 100644 about_me.txt
      create mode 100644 week2/hello_copy.txt
6. Link local repository to GitHub
   - Command: git remote add origin https://github.com/marycynthia12/my-first-project.git  
   - Purpose: Connected the local repo to the remote repository.
7. Rename branch to main
   - Command: git branch -M main
   - Purpose: Ensured branch naming matches GitHub convention.
8. Push local repository to GitHub 
   - Command: git push -u origin main  
   - Purpose: Uploaded local commits to GitHub and sets upstream branch.  
9. Move to parent directory 
    - Command: cd ..
    - Purpose: Navigated back one level.
10. Clone the repository
    - Command: git clone https://github.com/marycynthia12/my-first-project.git  
    - Purpose: Created a local copy of the remote repository.
11. list the directories 
    - Command: ls
    - Purpose: listed all folders including the just created'MY-FIRST-PROJECT'
12. Enter cloned repository 
    - Command: cd my-first-project
    - Purpose: Navigated into the cloned folder.
    - Output: Cloning into my-first-project
13. Create a new file goals.txt
    - Command: touch goals.txt  
    - Purpose: Created an empty text file.
14. Edit file using Nano 
    - Command: nano goals.txt  
    - Purpose: Opens the file in a text editor and edited it.  
    - Save and Exit: CTRL + O → Enter → CTRL + X
15. Display file content 
    - Command: cat goals.txt  
16. Stage the new file  
    - Command: git add goals.txt  
    - Purpose: Prepares the new file for commit.
17. Commit the new file 
    - Command: git commit -m "Add programming goals file"  
18. Push changes to GitHub
    - Command: git push

<img width="1366" height="768" alt="week2 assignment3" src="https://github.com/user-attachments/assets/4576b074-d62a-4adc-8f7b-ae90fae7f4b6" />
<img width="1366" height="768" alt="week2 assignment2" src="https://github.com/user-attachments/assets/76ea6ec1-6b34-484c-9b49-8831eb9be4e9" />
<img width="1366" height="768" alt="week2 assignment1" src="https://github.com/user-attachments/assets/3a342466-affc-4fd5-bcca-48cfb86bb86f" />
