# Contributing to Rocketry Avionics

First off, thank you for contributing to the Rocketry Avionics team at BITS Goa! We rely on a streamlined "Fork and Pull" workflow to keep our repositories stable and our avionics projects moving forward safely. 

Please follow the guidelines below when making changes to any of our hardware or software repositories.

---

## Pushing Your Work

To contribute code, PCB designs, or documentation, you will use your own personal copy of the repository. **You do not need to create separate branches for this workflow.**

1. **Fork the Repository:** Click the "Fork" button in the top right corner of the target repository's page on GitHub. This creates a personal copy of the project under your own GitHub account.
2. **Clone Your Fork:** Clone your newly forked repository to your local machine to start working.
<br>Use below command in the bash/terminal:<br>
`git clone <repo_link>`

3. **Commit:** Make your changes locally. When you are ready, commit your work
<br>Use below command in the bash/terminal:<br>
`git add .`<br>
`git commit -m "<message for commit>"`

4. **Push:** Push it directly to your fork's `main` branch
<br>Use below command in the bash/terminal:<br>
`git push origin main`

5. **Create a Custom Pull Request:** Go to the original repository in the Rocketry Avionics organization. You will see a prompt to create a Pull Request across forks. Submit the custom PR with a clear description of your changes.

6. **Wait for Review:** A maintainer will review your work. Please be patient and wait for them to request changes or accept/merge your Pull Request.

---

## Pulling the Latest Changes

As the team continues to work, the original repository will be updated. You must keep your personal fork up to date with these new changes before making new PRs.

1. **Use Sync Fork:** Navigate to your forked repository on GitHub. Click the **"Sync fork"** button to pull the latest updates from the organization's main repository into your fork.
2. **Pull Locally:** Bring those synced changes down to your local computer by running:
    `git pull origin main`
3. **Solve Merge Conflicts:** If your local changes conflict with the updates you just pulled, Git will notify you. Open the conflicting files, resolve the discrepancies manually, save them, and then commit the resolved files before pushing again.