---
class: 第48届世界技能大赛网络系统管理项目中国集训队
document: 集训日志
author: 黄道金
role: 教练
created_at: 2026.03.20
updated_at: 2026.03.20
module: Linux
task: Git 应用实践
objectives:

contents:

summary:
  objective_achievement:

  shortcomings:

  improvement_plan:
---

# Git 应用实践

Git is a distributed version control system that is widely used for software development and other version control tasks. 

GitHub is a web-based platform that provides hosting for software development and version control using Git.

Gitee is a Chinese web-based platform that provides hosting for software development and version control using Git, similar to GitHub but tailored for users in China.

## 任务(Tasks)


### Install and Configure Git

- Install git on your local machine.
- Configure your Git username and email.
- Check your Git configuration.

### Register and Set Up GitHub Account
- Create a GitHub account if you don't have one.
- Set up your GitHub profile.
- Generate an SSH key and add it to your GitHub account.
- Configure ssh config file to use the SSH key for GitHub.
- Test your SSH connection to GitHub.

### Repository

- Create a new repository on GitHub.
- Clone the repository to your local machine.
- Create a new file in the repository and commit the changes.
- Push the changes to GitHub.

### Branching and Merging

- Create a new branch for a feature or bug fix.
- Make changes in the new branch and commit them.
- Merge the branch back to the main branch.
- Resolve any merge conflicts that arise during the merge process.
- Push the merged changes to GitHub.

### Collaborating with Others

- Invite collaborators to your GitHub repository.
- Collaborate on a project by creating branches, making changes, and merging them.
- Use pull requests to review and discuss changes before merging them into the main branch.
- Use GitHub Issues to track bugs and feature requests for your project.
- Use GitHub Projects to manage and organize your work on the repository.

### Use VSCode with GitHub

- Install the VSCode as your code editor.
- Install the GitHub extension for VSCode.
- Use VSCode to clone repositories, create branches, commit changes, and push to GitHub.

### Use GitHub Actions for CI/CD

- Set up a GitHub Actions workflow to automate testing and deployment of your code.
  - Create a workflow file in your repository.
  - Define the steps for your workflow, such as deploying mkdocs to a server or GitHub Pages.


### Gitea

- Install Gitea on a local server or use a hosted Gitea service.
- Create a new repository on Gitea.
- Clone the repository to your local machine.
- Create a new file in the repository and commit the changes.
- Push the changes to Gitea.


## 原理和技能点(Principles and Skills)

### What is Git?

Git is a `free and open source` distributed version control system designed to handle everything from small to very large projects with speed and efficiency. It allows multiple developers to work on the same codebase simultaneously without conflicts, and it keeps track of all changes made to the code over time. Git provides features such as branching and merging, which enable developers to work on different features or bug fixes independently and then merge their changes back into the main codebase when they are ready. Git also allows developers to collaborate on projects by sharing their code and changes with others through platforms like GitHub and Gitee.

### What is GitHub?

GitHub is a web-based platform that provides hosting for software development and version control using Git. It offers a range of features for collaborative coding, including issue tracking, project management, and code review. GitHub allows developers to create repositories to store their code, collaborate with other developers through pull requests, and manage their projects using tools like GitHub Issues and GitHub Projects. It also provides integration with various third-party services and tools to enhance the development workflow.

### How to install and configure Git?

#### Install Git

**On Windows:**
 1. Download the Git installer from the official Git website: <https://git-scm.com>.
 2. Run the installer and follow the prompts to complete the installation.
 3. Open the command tool (such as CMD, PowerShell, or Git Bash) and verify the installation by running the command: `git --version`.

**On Linux(Debian 13):**
  1. Open a terminal and update the package index: `sudo apt update`.
  2. Install Git using the command: `sudo apt install git`.
  3. Verify the installation by running the command: `git --version`.

### How to configure Git?

Git requires you to set up your username and email address, which will be associated with your commits. You can configure Git using the following commands:

```bash
git config --global user.name "Your Name"
git config --global user.email "Your@email"
```

Check your Git configuration by running the command: `git config --list`.


### How to register and set up a GitHub account?

#### Sign up for a GitHub account
1. Go to the GitHub website: <https://github.com>.
2. Click on the "Sign up" button and follow the prompts to create a new account(you will need to provide a username, email address, and password, recommend the same as your Git configuration).
3. Verify your email address and complete the account setup process.

#### Set up ssh key for GitHub
There are multiple ways to authenticate and connect to GitHub, such as HTTPS, SSH, and GitHub CLI. In this demonstration, we will use SSH for secure and convenient authentication.

1. Generate an SSH key pair on your local machine using the following command:

```bash
ssh-keygen -t ed25519 -C "Your Email"
```

1. Follow the prompts to save the key pair to the default location (usually `~/.ssh/id_ed25519`).
2. Add the SSH key to the ssh config file to use it for GitHub:

```bash
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
```

3. Add the SSH key to your GitHub account:
   - Copy the contents of the public key file (usually `~/.ssh/id_ed25519.pub`) to your clipboard.
   - Go to your GitHub account settings, navigate to "SSH and GPG keys," and click on "New SSH key."
   - Paste the public key into the "Key" field, give it a title, and save it.

4. Test your SSH connection to GitHub by running the command:
   
```bash
ssh -T git@github.com
```

If the connection is successful, you should see a message like "Hi username! You've successfully authenticated, but GitHub does not provide shell access."

### How to create and manage repositories on GitHub?

#### Create a new repository on GitHub

1. Go to your GitHub account and click on the "Repositories" tab.
2. Click on the "New" button to create a new repository.
3. Fill in the repository name, description (optional), and choose the visibility (public or private).
4. Click on "Create repository" to complete the process.

#### Clone the repository to your local machine

1. Copy the SSH URL of the repository (e.g., `git@github.com:username/repository.git`).
2. Open a terminal on your local machine and navigate to the directory where you want to clone the repository.
3. Run the following command to clone the repository:

```bash
git clone git@github.com:username/repository.git
```

Complete the cloning process, and you will have a local copy of the repository on your machine.

#### Create a new file, commit changes, and push to GitHub

1. Navigate to the cloned repository on your local machine.
2. Create a new file (e.g., `README.md`) and add some content to it.
3. Stage the changes by running the command:

```bash
git add README.md
```
4. Commit the changes with a descriptive message:

```bash
git commit -m "Add README file"
```
5. Push the changes to GitHub:

```bash
git push origin main
```

The changes will be uploaded to the GitHub repository, and the other collaborators will be able to see the new file and its content.


### How to use branching and merging in Git?

Branching and merging are fundamental features of Git that allow developers to work on different features or bug fixes independently and then merge their changes back into the main codebase when they are ready.

#### Create a new branch

1. To create a new branch, use the following command:

```bash
git branch feature-branch
```

2. Switch to the new branch:

```bash
git checkout feature-branch
```

You can use the `git checkout -b feature-branch` command to create and switch to the new branch in one step.

Now you can make changes in the `feature-branch` without affecting the `main` branch.

#### Merge the branch back to the main branch

1. First, switch back to the main branch:

```bash
git checkout main
```

2. Merge the feature branch into the main branch:

```bash
git merge feature-branch
```

If there are any conflicts between the branches, Git will prompt you to resolve them. You will need to open the conflicting files, manually edit them to resolve the conflicts, and then stage the resolved files:

```bash
git add <resolved-file>
git commit -m "Resolve merge conflicts"
```

3. Finally, push the merged changes to GitHub:

```bash
git push origin main
```

### How to collaborate with others using GitHub?

GitHub provides several features to facilitate collaboration among developers, such as pull requests, issues, and project management tools.

#### Invite collaborators to your GitHub repository

1. Go to your GitHub repository and click on the "Settings" tab.
2. Click on "Manage access" in the left sidebar.
3. Click on the "Invite a collaborator" button and enter the GitHub username of the person you want to invite.
4. Click on "Add collaborator" to send the invitation.
5. The invited collaborator will receive an email notification and can accept the invitation to gain access to the repository.
6. Once the collaborator has accepted the invitation, they can clone the repository, create branches, make changes, and push their changes to GitHub.

#### Use pull requests to review and discuss changes

1. After making changes in a feature branch, push the branch to GitHub:

```bash
git push origin feature-branch
```

2. Go to the GitHub repository and click on the "Pull requests" tab.
3. Click on the "New pull request" button and select the feature branch you want to merge into the main branch.
4. Add a title and description for the pull request, and click on "Create pull request." 
5. Other collaborators can review the pull request, leave comments, and suggest changes. Once the pull request is approved, it can be merged into the main branch.
6. To merge the pull request, click on the "Merge pull request" button and confirm the merge. The changes will be merged into the main branch, and you can delete the feature branch if it is no longer needed.

#### Update codes on local machine

When collaborating with others, you may need to update your local codebase with the latest changes from the remote repository. You can do this by using the following commands:

1. Fetch the latest changes from the remote repository:

```bash
git pull 
```
This command will fetch the latest changes and merge them into your current branch. If there are any conflicts, you will need to resolve them before you can complete the pull.

2. Using `git status` to check the status of your local repository and see if there are any changes that need to be committed or pushed.


#### Other collaboration features

1. Use GitHub Issues to track bugs and feature requests for your project. You can create new issues, assign them to collaborators, and track their progress.
2. Use GitHub Projects to manage and organize your work on the repository. You can create project boards, add issues and pull requests to the boards, and track the progress of your work.
3. Use GitHub Discussions to have conversations and discussions with your collaborators about the project. You can create new discussion threads, reply to existing threads, and share ideas and feedback.
4. Use GitHub Wiki to create and maintain documentation for your project. You can create new wiki pages, edit existing pages, and organize the documentation in a structured way.
5. Use GitHub Actions to automate workflows and tasks for your repository. You can create custom workflows to automate testing, deployment, and other tasks related to your project.
6. Use GitHub Pages to host static websites directly from your GitHub repository. You can create a website for your project using GitHub Pages and customize it with your own domain name.

#### Some tips for effective collaboration on GitHub

- Codes standard: Establish coding standards and guidelines for your project to ensure consistency and readability of the codebase.
- Frequent synchronization: Regularly pull the latest changes from the remote repository to keep your local codebase up to date and avoid conflicts.
- Small and focused commits: Make small and focused commits with descriptive messages to make it easier for others to understand the changes you have made.
- Small PRs: Create small pull requests that focus on a specific feature or bug fix to make it easier for reviewers to understand and review the changes.
- Regular branch cleanup: Regularly delete branches that are no longer needed to keep the repository clean and organized.

### How to use VSCode with GitHub?

VSCode is a popular code editor that provides built-in support for Git and GitHub. You can use VSCode to manage your Git repositories, create branches, commit changes, and push to GitHub.

- Install the GitHub extension for VSCode to enhance your GitHub workflow. This extension provides features such as pull request management, issue tracking, and code review directly within VSCode.
- Use the Source Control panel in VSCode to view the status of your Git repository, stage changes, and commit them. You can also use the built-in terminal in VSCode to run Git commands directly from the editor.
- Use the GitHub extension to create and manage pull requests, review code changes, and collaborate with other developers on GitHub without leaving VSCode.


### How to use GitHub Actions for CI/CD?

GitHub Actions is a powerful feature that allows you to automate workflows and tasks for your repository. You can use GitHub Actions to set up continuous integration and continuous deployment (CI/CD) pipelines for your project.

- Create a workflow file in your repository (e.g., `.github/workflows/deploy.yml`) to define the steps for your CI/CD pipeline.
- Define the steps for your workflow, such as running tests, building your code, and deploying your application. You can use pre-built actions from the GitHub Marketplace or create your own custom actions to perform specific tasks.
- Configure the workflow to trigger on specific events, such as pushes to the main branch or pull requests. This allows you to automate the testing and deployment process whenever changes are made to your codebase.

#### Example 1: Deploying the code to a server

```yaml
# This is a workflow to deploy the files to the server

name: Deploy to server

# Controls when the workflow will run
on:
  # Triggers the workflow on push or pull request events but only for the "main" branch
  push:
    branches: [ "main" ]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# A workflow run is made up of one or more jobs that can run sequentially or in parallel
jobs:
  # This workflow contains a single job called "deploy"
  deploy:
    # The type of runner that the job will run on
    runs-on: ubuntu-latest

    # Steps represent a sequence of tasks that will be executed as part of the job
    steps:
      # Checks-out your repository under $GITHUB_WORKSPACE, so your job can access it
      - uses: actions/checkout@v4

      # Deploy the files to the server using rsync
      - name: Rsync Deployments Action
        uses: Burnett01/rsync-deployments@7.0.1
        with:
          switches: -avzr --delete --exclude .git --exclude .github --exclude .gitignore 
          #path:
          remote_path: ${{ secrets.SSH_PATH }}
          remote_host: ${{ secrets.SSH_HOST }}
          remote_port: ${{ secrets.SSH_PORT }}
          remote_user: ${{ secrets.SSH_USER }}
          remote_key: ${{ secrets.SSH_KEY }}
```

#### Example 2: Deploying mkdocs to website

```yaml
name: Deploy mkdocs site to https://itnsa.cn

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Install the latest version of uv
        uses: astral-sh/setup-uv@v6
        with:
          version: latest
          enable-cache: true
          
      - name: Install dependencies
        run: uv sync

      - name: Build the site
        run: uv run mkdocs build --site-dir site

      - name: Deploy to itnsa.cn
        uses: burnett01/rsync-deployments@7.0.2
        with:
          switches: -avzr --delete
          path: site/
          remote_path: ${{ secrets.SSH_PATH }}
          remote_host: ${{ secrets.SSH_HOST }}
          remote_port: ${{ secrets.SSH_PORT }}
          remote_user: ${{ secrets.SSH_USER }}
          remote_key: ${{ secrets.SSH_KEY }}
```

### Common Git commands

- `git clone` 克隆远程仓库到本地
- `git status` 查看文件状态
- `git add` 添加文件到暂存区
- `git commit` 提交代码到本地仓库
  - `git commit -m "提交信息"` 提交代码并添加提交信息
  - `git commit -a` 提交所有已保存的文件
  - `git commit --amend` 修改上一次提交信息
- `git push` 推送本地代码到远程仓库
- `git pull` 拉取远程仓库代码到本地
- `git remote` 查看远程仓库
  - `git remote -v` 查看远程仓库详细信息 
- `git shortlog` 查看提交日志
- `git log` 查看提交日志
  - `git log --oneline` 查看简洁提交日志
  - `git log --graph` 查看提交日志图形化
  - `git log --author="Your Name"` 查看指定作者的提交日志
  - `git log --all` 查看所有分支的提交日志
  - `git log --grep="keyword"` 查看包含关键字的提交日志
  - `git log --shortstat` 查看提交日志的简要统计
  - `git log --since="2 weeks ago" -- main.py` 查看两周内对 main.py 文件的更改提交日志
  - `git log --after="2024-11-01" --before="2024-11-21"` 查看 2024-11-01 到 2024-11-21 之间的提交日志
  - `git log --branches="master"` 查看指定分支的提交日志
  - `git log --help` 查看帮助
- `git branch` 操作分支
  - `git branch` 查看分支，等同于 `git branch --list` 
  - `git branch --all` 查看所有分支, 包括远程分支
  - `git branch --remotes` 查看远程分支
  - `git branch --merged` 查看已合并的分支
  - `git branch --no-merged` 查看未合并的分支
  - `git branch branch_name` 创建分支
  - `git branch --copy branch_name new_branch` 复制分支
  - `git branch --delete branch_name` 删除分支
  - `git branch --move old_branch new_branch` 重命名分支
  - `git branch --help` 查看帮助
- `git checkout` 切换分支
- `git merge` 合并分支
- `git reset` 回退版本
- `git rebase` 变基
- `git tag` 打标签
- `git help` 查看帮助


## 延伸(Extension)

- How to set up your own Git server using Gitea?
- What are the differences between Git and SVN?

## 参考资料(References)

- [Git official documentation](https://git-scm.com/learn)
- [GitHub official documentation](https://docs.github.com/en)