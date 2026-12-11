<!---
{
  "id": "e500eb07-846e-4250-aa0b-a2c9d2117af0",
  "teaches": "Git: Cloning a Repository from Machine to Machine",
  "depends_on": ["650920e2-edbe-4dc5-8a0c-96e7d76344e3", "b9e0a0a7-cce1-4d14-ae1c-5f8f57472c46"],
  "author": "Stephan Bökelmann",
  "first_used": "2026-12-11",
  "keywords": ["git", "ssh", "clone", "remote", "non-bare repository"]
}
--->

# Git: Cloning a Repository from Machine to Machine

## 1) Introduction
In the exercise [Git: Using Git over SSH on Your Own Remote-Machine](https://github.com/STEMgraph/650920e2-edbe-4dc5-8a0c-96e7d76344e3) you created a **bare repository** on a server and used it as a central meeting point. But Git is a *distributed* version control system: every clone is a complete repository with the full history. There is no technical need for a central server at all.

In this exercise you clone a repository **directly from one working machine to another**, without a bare repository in between. The repository you clone from is a normal one, with a working directory in which somebody (you!) is editing files.

This is useful when you want to:
- continue your work on a second machine (laptop, lab computer, virtual machine),
- hand a project to a colleague who has SSH access to your machine,
- understand what `origin` really is: nothing more than a name for the place you cloned from.

You will also run into a deliberate error. Pushing back into a repository that has a checked-out working directory is refused by Git. Understanding *why* explains the purpose of bare repositories much better than any definition.

We call the two machines **A** (where the project already exists) and **B** (where you want a copy). B must be able to reach A via SSH. If you only have one remote machine, let the remote machine be A and your local computer be B.

### 1.1) Further Readings and Other Sources
- [Pro Git, Chapter 4.1: The Protocols](https://git-scm.com/book/en/v2/Git-on-the-Server-The-Protocols)
- [Git Documentation: git-clone](https://git-scm.com/docs/git-clone)
- [Git Documentation: receive.denyCurrentBranch](https://git-scm.com/docs/git-config#Documentation/git-config.txt-receivedenyCurrentBranch)

## 2) Tasks
1. **Prepare a Project on Machine A**: Log in to machine A and create a small, normal (non-bare) repository in your home directory:

   ```bash
   mkdir ~/m2m-project && cd ~/m2m-project
   git init
   echo "Created on machine A" > README.md
   git add README.md
   git commit -m "Initial commit on A"
   ```

   Run `ls -a` and compare what you see to the content of the bare repository from the previous exercise.

2. **Clone from A to B**: Switch to machine B. Make sure you can log in to A with your key pair, then clone:

   ```bash
   git clone <your-user>@<machine-a>:m2m-project
   cd m2m-project
   ```

   A path without a leading `/` is interpreted relative to your home directory on A.

3. **Inspect What You Got**: On B, run the following commands and explain each output to yourself:

   ```bash
   git log --oneline
   git remote -v
   git branch -a
   git status
   ```

4. **Commit on B**: Change the project on B.

   ```bash
   echo "Edited on machine B" >> README.md
   git commit -am "Update from B"
   ```

5. **Try to Push Back**: Still on B, try to send your commit to A:

   ```bash
   git push origin master
   ```

   Read the error message carefully. Git refuses with `refusing to update checked out branch` and `[remote rejected] master -> master (branch is currently checked out)`.

<details>
  <summary>Why does Git refuse?</summary>
  On A, the branch `master` is checked out: the files in the working directory correspond to the latest commit of `master`. If your push moved `master` to a new commit, the files on A would suddenly no longer match the branch, and whoever works on A would see confusing "changes" they never made. A bare repository has no working directory, so this problem cannot occur there.
</details>

6. **Push to a Different Branch Instead**: A branch that is not checked out on A can be updated without any problem. Push your `master` into a new branch on A:

   ```bash
   git push origin master:from-b
   ```

7. **Integrate on A**: Log in to A again and look at what arrived:

   ```bash
   cd ~/m2m-project
   git branch
   git log --oneline --all
   git merge from-b
   cat README.md
   git branch -d from-b
   ```

8. **Update B**: Add another commit on A, then go back to B and fetch it:

   ```bash
   git pull
   git log --oneline
   ```

9. **The Other Direction (Optional)**: If machine A can also reach machine B via SSH, you do not need the detour over a branch. On A, register B as a remote and pull from it directly:

   ```bash
   git remote add b <your-user>@<machine-b>:m2m-project
   git pull b master
   ```

## 3) Questions
1. What exactly is `origin` in the clone on machine B?
2. Which commits and branches does `git clone` transfer, and which branch is checked out afterwards?
3. Why is pushing to a checked-out branch refused, but pushing to `from-b` accepted?
4. What is the difference between a bare and a non-bare repository when you look at the directory content?
5. In which situations is a direct clone between two machines sufficient, and when would you prefer a bare repository on a server?
6. What would you have to change if the repository on A were located at `/srv/projects/m2m-project` instead of in your home directory?

## 4) Advice
Cloning directly between machines is the fastest way to move a project, but it becomes uncomfortable as soon as changes flow in both directions regularly. The rule of thumb: **pull from repositories people work in, push only to bare repositories.** If you find yourself pushing to helper branches like `from-b` all the time, it is time for a central bare repository again.

When two machines both produce commits, their histories will sooner or later diverge. How to deal with that is the topic of [Git: Fetch, Pull and Tracking Branches](https://github.com/STEMgraph/462165a5-597f-4f2d-9e2b-79d8f4de19da). If one of your machines has no network connection at all, have a look at [Git: Transferring a Repository with git bundle](https://github.com/STEMgraph/135fbba8-7a03-459c-810b-4d63c858d5ce).
