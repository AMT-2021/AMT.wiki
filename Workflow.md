In this page you'll find the workflow for this repository. 

# Issues
A new branch must be created when you work on an issue.

# Branches

## Main branch & Dev Branch
There will be two principals branch, the Main and the Dev one. The main will be the stable one ready anytime for release. The Dev one will be the one where the features are 
implemented on. 

## Features branches
A feature branch name must have the following name structure: "*featureName*-fb" .

One branch per feature. A feature branch must be forked only from the Dev branch.
A feature branch must be deleted after it has been merged into the Dev branch.


## Commits
When working on a feature branch, Do small frequent commits.

## Pull Requests
A Pull Request must:
1. Be small in terms of amounts of code modified.
2. Have a detailed description of what the pull request resolve.
2. Have screenshots of the changes in case of a frontend modification.
2. Pass the CI
3. Be reviewed and accepted by at least one colleague

# Releases
Follow these steps when a release is to be made
1. Be assured that the Dev branch pass the CI
2. Create a new release from the Dev branch
2. If the release is approved by the scrum master, Merge crush the Dev branch into the Main

 
