# QGIS Development platform migration plan

NOTE : this is an ongoing work and will need approval once it is done. Do not take it as a fixed plan. Contributions welcome, please get in touch if you want to participate.

This draft takes Gitlab as a target.

## Requirements

Issue tracker
- migration of issues 
- migration of issues trackers
- migration of issues categories
- migration of issues status
- migration of issues assignments
- migration of issues Ids
- migration of issues URL
- migration of issues attachment
- migration of issue creation date
- migration of issue content formatting
- migration of internal linking between issues
- migration of references between issues
- migration of references between issues and PR / commits
- migration of versions / roadmaps in issues
- migration of comments author
- migration of comments dates
- migration of issue creator
- migration of user mapping
- migration of roadmap items ( = milestones)
- migration of notifications parameters for each issue/user

Code tracker
- migration of source code and history ( git repository)
- migration of PRs
- migration of PRs authors
- migration of PRs comments
- migration of code comments in PRs reviews

Various
- Opensource solution
- Allow to backups of our issues, code, PRs

## Actions plan

- Try a migration of issues from Redmine to a Gitlab instance with the requirements above
- Decide between in-house or gitlab.com ( needed for item below)
- Define user mapping between Redmine users and Gitlab
  - email users so they create an account on the target platform if they want to have their issues and comments still assigned. 
  - Also an opportunity to ask them nicely to clean their issues in redmine.
- Determine how much users kept and lost
- Take the decision to apply the plan
- Make public announcement on the forthcoming change
- Define an issue management policy using labels
- Put Redmine in read-only mode
- Launch the real migration of issues
- Make public announcement on the change
- Do a issue triage
- Have Gitlab as a mirror of GitHub Code
- Make Github read-only ( Code & PR)
- Import GitHub code and PRs to GitLab
- Switch code and PR references to Gitlab in all documents
- Document how to input a new issue
- Setup a code mirror on GitHub to keep Travis CI happy
- Convert Travis scripts to GitLab CI
- Shutdown Redmine

