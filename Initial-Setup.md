## Creating and Syncing a Git Repository

Managing your application's code using Git and GitHub ensures version control and collaboration efficiency.

1. **Create a Local Repository Folder:**
    
    - Open your terminal or command prompt.
    - Create a new directory for your project:
        
        
        `mkdir tech501-sparta-app cd tech501-sparta-app`
        `cd tech501-sparta-app`
        
    - **Explanation:**
        - `mkdir tech501-sparta-app`: Creates a new folder named `tech501-sparta-app`.
        - `cd tech501-sparta-app`: Navigates into the newly created directory.
2. **Initialize Git and Commit:**
    
    - Initialize a new Git repository:
        
        
        `git init`
        
        - **Explanation:** `git init` sets up a new Git repository in the current directory.
    - Rename the default branch from `master` to `main`:
        
        
        `git branch -m master main`
        
        - **Explanation:** Modern Git practices use `main` as the default branch name.
    - Add all files to the staging area:
        
        
        `git add .`
        
        - **Explanation:** `git add .` stages all files in the current directory for the next commit.
    - Commit the changes with a descriptive message:
        
        
        `git commit -m "Initial commit"`
        
        - **Explanation:** `git commit` records the staged changes with the message "Initial commit".
3. **Create a GitHub Repository:**
    
    - Navigate to [GitHub](https://github.com/) and create a new repository named `tech501-sparta-app`.
    - Ensure the repository name matches your local folder for consistency.
4. **Push Local Repository to GitHub:**
    
    - Add the remote repository:
        
        
        `git remote add origin https://github.com/Haashimc123/tech501-sparta-app.git`
        
        - **Explanation:** Links your local repository to the GitHub repository.
    - Push the commits to GitHub:
        
        
        `git push -u origin main`
        
        - **Explanation:** `git push` uploads your local commits to GitHub. The `-u` flag sets `origin main` as the default upstream branch.
