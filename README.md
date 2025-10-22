# commit_readme
This is a presentation on commits and their importance not only on Github.


#Summary
1- What's a commit ?
2- Why commits matter ?
3- Commits conventions
    Basic format
    Common types
    Examples
4- Best practices


#1- What's a commit ?

A commit is a record of changes made to a Git repository. It's a snapchat of our project at each changes of it. The commit had a message describing what was changed on a file or directory.

It helps you to track the project history at anytime. We can also revert to prévious versions when needed. It's essential to collaborate with others developers. 


#2- Why commits matter ?

Making frequent and well written commits is essential because it improves readability of project's history, simplifies understanding changes, eases identify when bug was introduce, is easier for teammates to follow the development.


#3- Commit message conventions

To keep a clean history, developers use specific conventions. The most popular one is the Conventional Commits Standard.

-- Basic format
"<type>(<scope>): <short message>"

[Optional detailed description]
[Optional footer, references to issues or breaking changes]

-- Common types
Type        |   Meaning
             
feat        |   Adds new feature
fix         |   fix bug
docs        |   Documentation changes
style       |   style updates
refactor    |   restructuring code
test        |   add or update test
chore       |   routine tasks

-- Examples
feat: add script that do whatever
fix: fix error on something
docs: update guide on README


#4 Best practices

Make not too long commits (not over 70 characteres)
Write clear commits (entire words)
Never write file or directory name in commit
Never write project name in commit
Follow commit convention to ensure consistency an clarity.
