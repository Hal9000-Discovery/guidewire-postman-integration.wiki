
---

# 📄 Page 4: **Usage Guide – CI/CD with GitHub Actions**

👉 This page answers: *“How do tests run automatically?”*

```markdown
# Usage Guide – CI/CD with GitHub Actions

← Back to [[End-to-End Usage Guide]]

This page explains how API tests are executed automatically using GitHub Actions.

---

## Purpose

CI/CD ensures:
- Consistent execution
- Early failure detection
- Repeatable regression testing

---

## Triggering the Pipeline

The pipeline runs when:
- A Pull Request is merged into `main`
- (Optionally) on a schedule

```text
Git Push / Merge
       |
       v
GitHub Actions
```

***
**Role of Pull Requests**
All changes should go through:
- Feature branch
- Pull Request
- Review and approval

This applies to:
- Tests
- Mocks
- Documentation

***
**CI Responsibilities**
CI:
- Executes tests
- Collects results
- Reports failures

CI does not:
- Interpret test intent
- Make quality decisions
- Use AI


***
**Step 1: Check Where You are (Local)**
In Git Bash, inside your project:

```
git status
```

You should see:
- Either. "working tree clean"
- Or local changes

***
**Step 2: Make Sure You'r On Main
```
git branch
```

if not on main, switch:
```
git checkout main
```
<img width="618" height="465" alt="GitBash_GitStatus_Git_branch" src="https://github.com/user-attachments/assets/4cc1e04d-38be-4fc9-845e-613647697369" />


***
**Step 3: Pull Latest Changes from GitHub**
This will bring down the updated README.md and any other changes.
```
git pull origin main
```
What this does:
- Fetches remote changes
- Merges them into your local branch
Now you local repo contains:
- Updated README.md
- All remote changes
<img width="622" height="467" alt="GitBash_GitPull" src="https://github.com/user-attachments/assets/4b6d61f5-ce2a-455a-99f3-5f1378bbc55f" />

***
**IF you get a warning message about divergent branches**
Run:
```
git pull --rebase origin main
```
this keeps history cleaner

***
**Step 4: Verify You Have the Updated README**
Open your project folder and confirm:
- README.md contains your GitHub edits
- git status shows cleang

<img width="620" height="470" alt="GitBash_Readme" src="https://github.com/user-attachments/assets/b5cbc142-4a13-4e00-8b17-6d20f1ffcec8" />



← Next: [[Usage Guide – Newman Execution & Reports]]

***
** Open .gitignore

```
# Ignore Newman test output
policycenter-tests/newman-results.json

```

```
git add .gitignore
git commit -m "Ignore Newman generated results file"
git push origin main
````
Commit and push
<img width="625" height="1014" alt="GitBash_commit and push" src="https://github.com/user-attachments/assets/09264918-6cb6-489a-8b4c-8728f8647c01" />



***
Here's the actual flow:

```
Local Postman Tests
      |
      v
Git Commit
      |
      v
Push / Merge to main
      |
      v
GitHub Actions
      |
      v
Newman Runs
      |
      v
Pass / Fail
```




← Back to [[End-to-End Usage Guide]]
