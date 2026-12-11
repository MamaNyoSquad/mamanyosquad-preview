> [!NOTE]
>
> this README is still work in progress. this will disappear when it's done.

> [!TIP]
> 
> You can replace the contents of this README if the design you're incubating is slated for the prod sites (eg. `MamaNyoSquad/mamanyosquad.github.io` or `MamaNyoSquad/publishing`).
>
> If such design graduates to prod, be sure to add the prod deploy date on the end of this document. **Read on for further.**

<div align="center">

  <br>
  <br>

  # `replicate-for-commit`

  Staging the designs for incubation and potential deployment

  <br>
  <br>

</div>

## What's this branch all about?

This will be the main focal point with regards to creating your design incubation family.

While this branch have minimal components, they are readily available once you're ready to propose your designs.

You can have as many as you like, but ensure that they must conform to the same design system. Otherwise, you must create a new branch for it.

<br>

## Before you begin

**Please note that our production sites on the #MamaNyoSquad ecosystem is wholly powered by GitHub Pages.** This integration allows us to broadcast our web presence without complications of web hosting.

[Learn more about GitHub Pages here.](https://docs.github.com/en/pages)

In relation to this, we have set up this branch to simulate what your branch will look like as if it's live on the web (under `localhost:1119`).

Additionally, our web files adapt to GitHub Pages rules, more notably in the 404 page. Continue reading for additional info.

## Getting started

Start by accessing the [Branches page](https://github.com/MamaNyoSquad/mamanyosquad-preview/branches) of this repository.

![Branches page of `MamaNyoSquad/mamanyosquad-preview`](md_files/github-branches.png)

Then, click the green button titled "New branch". On the dialog that appears, make sure that your new branch name must be the provisioning date in `YYYYMMDD` (eg. `20240518` for 18 May 2024).

_If you have multiple design ideas on the same incubation date, you can append `_x` to your branch name, where `x` is the iteration number (eg. `20240518_3` for the 3rd iteration in the 18 May 2024 incubation date)._

Make sure that the Source branch is set to `replicate-for-commit`.

!["Create a branch" dialog](md_files/create-a-branch-dialog.png)

Once you're done, click "Create new branch". It will direct you to the newly-created branch with the same contents as this one.

### Creating a local copy

Now that you're set with a new branch, it's time to create a local copy so that you can work on it on your workspace! You can do so in either ways:

#### GitHub Desktop

> [!NOTE]
> 
> Make sure to have GitHub Desktop installed before you clone the repo and switch to your new branch. If not, [download here](https://github.com/apps/desktop) or explore other options.

From the top-left portion of the window, click on "Current repository", then "Add", then "Clone repository...".

![Current repository > Add > Clone repository... (GitHub Desktop)](md_files/gh-desktop-clone-instr.png)

In the "Clone a repository" dialog box, switch the tab to URL, then key in either the repository URL or username/repo:

- Repository URL: `https://github.com/MamaNyoSquad/mamanyosquad-preview`
- Username/Repo: `MamaNyoSquad/mamanyosquad-preview`

!["Clone a repository" dialog (GitHub Desktop)](md_files/gh-desktop-clone-repo-dialog.png)

> [!CAUTION]
>
> The destination folder must be an empty one. Click "Choose..." to set the destination to any empty directory you want.
>
> To make things simple, ensure that the destination folder is the repository name.

#### Git CLI

TBD

#### Visual Studio Code (or derivatives)

TBD

#### GitHub Codespaces

> [!NOTE]
>
> GitHub Codespaces is powered by Visual Studio Code. [Click here for more info.](https://github.com/features/codespaces)

TBD

<!-- _Updated 24 May 2024 UTC_

# About Replicating this Branch

This branch is intended to be empty, but here are a few points to take note:

- `.devcontainer` should **NOT** be empty as to preview your web instance via either `localhost` or its provided URL. It contains files critical to creating a GitHub Codespace and is pre-prepared with commands to keep your Codespace terminal up-to-date.
  - Learn more about GitHub Codespaces [here](https://docs.github.com/en/codespaces/overview).
- To start working on your iteration, replicate this branch (and delete this README if you want to) -- then provision the Codespace. Details can be found in `CONTRIBUTING.md` of the `info` branch.
  - **IMPORTANT:** `index.html` and `404.html` is automatically provided on this branch for convenience.

Questions and concerns? You can raise your issue over on [Issues](https://github.com/MamaNyoSquad/mamanyosquad-preview/issues) or [Discussions](https://github.com/MamaNyoSquad/mamanyosquad-preview/discussions).

_**Enter the universe through the eyes of the Tengu! 💕**_ -->