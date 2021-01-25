# 1. Branch Naming

* Should be short, but descriptive
* Delete branches after they have merged
* Branch names should always be lowercase
* Only use hyphens (-) to separate words, not camelCase, nor snake_case.
* Branches should be short-lived; when a large amount of code is opened for a PR, the code review can be tedious.

<br  />

Branches should start with a token, followed by the issue #, followed by a brief description.
<br  />

When more than one person is working on the same feature, we may add the person's name at the end as such:

```
feat/issue-1/brief-description/celia
feat/issue-1/brief-description/michael
feat/issue-1/brief-description/daniel
feat/issue-1/brief-description/armando
```

Examples of tokens
```
feat                Feature I'm adding or expanding
bugfix              Bug fix or experiment
hotfix              Hot fix to be merged quickly
chore               Cleaning up / organizing code; chores!
docs                When adding or modifying documentation
refactor            Working on refactoring, no new code
task                Working on task
tests               When added tests or correcting tests
junk                Throwaway branch created to experiment
```

Git branches may be further tokenized:
```
feat/user-story-6/brief-description
feat/feat-area/feat-name
hotfix/brief-description
bugfix/issue-4/right-click-unavailable
```

Full example:
```
task/issue-1/migrating-db-to-mongodb
```

Searching made easy: 
```
git branch --list "feat/*"
```

<br  />

# 2. Conventional Commits

* A commit is one single logical change. Don't commit several logical changes, it ends up being harder to follow and understand.
* Use the interactive text editor to write meaningful commits `git commit` (omitting the -m).
* Commit often and early, but push less frequently (only when you're sure).

### Messages
Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

* Always lowercase
* Add a type at the beginning and include the references to the issues at the end
* Types possible:
 
```
feat    feature
fix     bug fix
docs    documentation
style   formatting, missing semi colons, etc.
refactor
test    when adding missing tests, or correcting
chore   maintain
build   affects build system or external dependencies
ci      change to CI configuration and scripts
perf    improves performance
```

* Example of a commit:
```
refactor: drop support for Java 8 #134 #123
```

### Reverting Commits
It might happen that we commit a change and push it to remote, but we need to undo it.

This calls for a revert `git revert HEAD`. This will open a text editor where you can write about why the commit needed to be reverted. When you're done, save and close the editor.

<br  />

# 3. PR naming convention

- Add a type at the beginning, followed by issue # and a brief description.
- Everything should be lowercase.

Example:
```
feat(issue-1): brief description
```

***Note: The person who creates the PR should also be the person to merge their PR.**

# 4. Workflow

### Gitflow Workflow

There will be 2 main branches: master/main and develop.

- The master/main branch shall remain untouched during the whole sprint.
- A develop branch is branched from master.
- Individual branches for features and bugs fixes will be created off of the develop branch and merged back to develop once they have been approved.
- When all features have been implemented for a sprint, the develop branch will be merged to master/main.

In short:
- During a sprint, instead of merging to master/main, merge to develop.
- At the end of each sprint, the develop branch will be merged to master.

### Notes
The person who opened a PR should also be the person to merge the PR.

As you are working on your feature or fix, stay up to date with the develop branch with `git pull --rebase.`

When your branch is ready for a merge, then clean up your commits with `git rebase -i`. Then, open a pull request to be reviewed.


