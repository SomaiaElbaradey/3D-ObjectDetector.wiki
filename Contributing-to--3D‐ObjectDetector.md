
## Git Flow Guide

This guide outlines the steps to contribute to the project following the pre-defined Git flow. Please follow the instructions carefully to ensure a smooth collaboration.

### 1. Fork the Repository

1. Navigate to the main repository code.
2. Click on the **Fork** button at the top right to create your own copy of the repository.

### 2. Add the Upstream Repository

After forking the repository, you need to add the original repository as the upstream remote:

```bash
git remote add upstream https://github.com/SomaiaElbaradey/3D-ObjectDetector.git
```

### 3. Create a Main Feature Branch

Create a new branch for your feature based on the `upstream/production` branch:

```bash
git checkout upstream/production
git checkout -b feat/{feat name}-base
```
### 4. Develop on Your Feature Branch

1. Make your changes on the `feat/{feat name}-base` branch.
2. Once you are satisfied with your changes, commit them:
please use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) 

    ```bash
    git add .
    git commit -m "Description of changes"
    ```

3. Push your changes to your forked repository

### 5. Create a New Development Feature Branch

1. Create a new branch from the `dev` branch for further development:

    ```bash
    git checkout upstream/dev
    git checkout -b feat/{feat name}-dev
    ```

2. Merge your main feature branch into the new development feature branch:

    ```bash
    git merge feat/{feat name}-base
    ```

### 6. Create Pull Requests (PRs)

#### 6.1 PR from Development Feature Branch to Upstream Development

1. Push your `feat/{feat name}-dev` branch to your forked repository:
2. Navigate to your fork on GitHub and create a pull request from `feat/{feat name}-dev` to `upstream/dev`.

#### 6.2 Draft PR from Feature Base to Upstream Production

1. Create a new draft pull request from `feat/{feat name}-base` to `upstream/production`. This PR should remain in draft status until the following conditions are met:
   - The `upstream/dev` branch has been merged.
   - You have cleared all necessary reviews and tests.

### 7. Final Steps

Once the `upstream/dev` branch is merged, and all required reviews and tests have been cleared, you can:

1. Change the draft PR status to ready for review.
2. Merge the PR from `feat/{feat name}-base` to `upstream/production` after review.


-----------------------------------------------------------------------------------------------------


## Reviewing PRs
Before reviewing a PR, make sure to check the PR labels and the issue description for context.

## PR Comments Ranking
### All comments **MUST** be ranked as follows:

Rank **(1)**: Critical issue — this is incorrect, and changes are required before merging.

Rank **(2)**: Pending clarification — waiting for the owner's response before proceeding.

Rank **(3)**: Suggestion — optional improvements for consideration.

Rank **(4)**: Praise — acknowledgment of good work.

### - Do not merge the PR if you have a Rank 1 or Rank 2 comments or if it has the label `don't merge yet`.
### - If a PR has received approvals from all team members but you believe it should not be merged yet, add the `don't merge yet` label.
### - If all team members have approved the PR without any critical comments, it's acceptable to merge it.




