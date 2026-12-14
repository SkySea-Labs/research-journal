# Set up your GitHub builder and research profile

These instructions use the verified current GitHub username, **SkySea-Labs**, and **SkySea** as the public display brand. The account rename from `AbeerAlhasan54` is complete. Replace remaining project placeholders before running commands.

## SkySea branding and account links

Use [github.com/SkySea-Labs](https://github.com/SkySea-Labs) for the profile and **SkySea** for the display name. The visual direction is a midnight sky meeting a luminous ocean: curiosity paired with careful measurement. The dark banner and avatar are project assets in `profile/assets/`.

GitHub's **Dark default** theme is an account preference. Visitors can use their own theme; the profile artwork is designed to remain legible in either setting.

If any local clones still use the old handle, update each remote URL:

```bash
git remote set-url origin https://github.com/SkySea-Labs/REPOSITORY_NAME.git
git remote -v
```

Links to an old profile do not redirect. Repository redirects normally exist, but can be displaced if somebody claims the old username and creates the same repository name, so update your links and remotes after a rename.

Sources: [GitHub Docs: Changing your username](https://docs.github.com/en/account-and-profile/how-tos/account-management/changing-your-username), [GitHub Docs: Username changes](https://docs.github.com/en/account-and-profile/concepts/username-changes), and [GitHub Docs: Managing your profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme).

## 1. Create the profile README

Create a **public** repository whose name exactly matches your GitHub username. Put a nonempty `README.md` in its root. GitHub displays that file on your profile. The supplied `profile/README.md` uses **SkySea** as its heading and links the three planned publication repositories. Confirm those repositories are available before publishing the profile. Copy the matching `assets/` folder alongside the README so the banner displays.

The profile repository is `SkySea-Labs/SkySea-Labs`. This special repository is separate from project repositories and displays **SkySea** as its heading.

Source: [GitHub Docs: Managing your profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme).

## 2. Start with one project and one research log

Use `uncertainty-lab` for the experiment, `decision-lab` for the interactive prototype, and `research-journal` for dated notes covering experiments, product decisions, and user insights. Keep product maturity and validation status explicit. Create another project repository when it has a distinct question or user workflow and a useful runnable baseline.

Keep planned ideas in the log or issues until they are ready. Add a project to the selected-work section only when it has evidence a reader can inspect.

## 3. Publish a local project

Run the starter experiment and tests first. Review which files will be included. Keep credentials, private data, virtual environments, and large generated assets out of version control.

For a project directory that is **not already a Git repository**:

```bash
git init -b main
git status
git add .
git diff --cached --stat
git commit -m "Add reproducible uncertainty experiment"
```

Create an empty repository named `uncertainty-lab` on GitHub. When you will push existing local files, leave the remote repository's README, license, and gitignore initialization options off to avoid a conflicting first commit. Authenticate Git to GitHub using a supported method such as GitHub CLI, a credential manager, or SSH.

```bash
git remote add origin https://github.com/SkySea-Labs/uncertainty-lab.git
git remote -v
git push -u origin main
```

If the directory already has Git history or an `origin` remote, inspect its state and preserve that history instead of repeating initialization commands. You can also use GitHub Desktop to publish through a graphical interface.

Source: [GitHub Docs: Adding locally hosted code to GitHub](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github).

## 4. Maintain daily evidence

After a useful unit of work, save the corresponding code, result, or note. Review the diff, commit with a specific message, and push. Examples: `Add risk-versus-coverage analysis`, `Record failed calibration hypothesis`, or `Fix metric handling for empty selections`.

Do not split a trivial change into many commits just to fill the activity graph. A thoughtful failed experiment or small verified contribution is meaningful work.

## 5. Curate your profile

GitHub allows **up to six repositories and gists combined** in your pins. Use only as many as you have strong examples. A good eventual selection could include your strongest working product prototype, its underlying evaluation study, one interpretability replication, one tool-use safety project, your build/research log, and a substantive open-source contribution.

Open your profile, choose **Customize your pins**, select the items, arrange their order, and save. Review this selection monthly.

Source: [GitHub Docs: Pinning items to your profile](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/pinning-items-to-your-profile).

## 6. Make the work reviewable

For each finished repository, provide a concise description, relevant topics, exact setup instructions, one key result or figure, a limitations section, and links to provenance and raw outputs. Select a suitable license for your original code after checking the terms of any code, data, or models you reuse.

For product prototypes, add the intended user, an example workflow, a screenshot or demo, current deployment status, and a separate section describing what has actually been learned from users. Invite specific feedback or a bounded contribution. Networking works best when another person can understand the artifact and the particular question you want help answering.

Copy `research-project-template.md` into a new project's root as `README.md`, and copy the issue templates into that project's `.github/ISSUE_TEMPLATE/` folder if useful. Keep only sections you will maintain.

Documentation verified against GitHub's official pages on 2026-12-14. Interface wording can change; the linked documentation is the source of truth.
