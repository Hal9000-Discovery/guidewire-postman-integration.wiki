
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
       |
       v
Newman CLI

```
The pipeline:
- Checks out the repository
- Runs Newman
- Produces test artifacts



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
Here's the actual flow: Continuous Integration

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
***
**What CI and CD Actually Mean**

***CI = Continuous Integration***
- Automatically test your code every time changes are merged.

In your project:
- You push Postman collection changes
- GitHub automatically runs Newman
- If tests fail -> build fails

CI answers:

  "Did we break anything?"

***
***CD = Continuous Delivery (or Deployment)***
There are two meanings:

**Continuous Delivery**
Code is:
- Tested automatically
- Ready to deploy
- But not deployed automatically

**Continuous Deployment**
Code is:
- Tested
- Automatically deployed to production

***
**In this project**
There is currently CI, but not CD because
- don't deploy a backend
- don't deploy an API
- are testing mocks


***
**What Yoy need for CI to Work**

To execute CI in GitHub:

**1. A GitHub repository**
```
guidewire-postman-integration
```

**2. A GitHub Actions workflow file**
```
.github/workflows/postman-ci.yml
```

```
name: PolicyCenter API CI

on:
  push:
    branches: [main]
  release:
    types: [published]

jobs:
  run-postman-tests:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "18"

      - name: Install Newman
        run: npm install -g newman

      - name: Run PolicyCenter API Tests
        run: |
          newman run policycenter-tests/PolicyCenter_API_Tests.postman_collection.json \
            -e policycenter-tests/PolicyCenter-Test.postman_environment.json



      # Temporary override with hardcoded mock server URL
      #- name: Run PolicyCenter API Tests
      #  run: |
      #    newman run policycenter-tests/PolicyCenter_API_Tests.postman_collection.json \
      #      --env-var pc_base_url=https://9045c893-f038-466b-b352-7888bc441db9.mock.pstmn.io

  docker-release-tests:
    name: Run PolicyCenter Tests via Docker (Release)
    runs-on: ubuntu-latest
    if: github.event_name == 'release'

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build Docker image for release
        run: |
          docker build -t policycenter-tests:${{ github.ref_name }} .

      - name: Run Docker container
        run: |
          docker run --rm policycenter-tests:${{ github.ref_name }}
```
***
**3. A Trigger

```
name: Postman CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
```

That means:
- Every push
- Every PR merge
Triggers CI.

***
**What You Must Do to Execute CI**
Just this:
```
git add .
git commit -m "Update tests"
git push origin main
```

That's it.
GitHub Actions automatically runs.

You do NOT manually run CI.


***
**Updated YAML (With Comments + added PR and Workflow button) sections


<img width="974" height="668" alt="Yaml_RunWorkflow Dispatch and PR" src="https://github.com/user-attachments/assets/e70c54d1-ede8-4fee-999d-454be08290d2" />


How to add file to trigger github actions
```
git status
git add .github/workflows/postman-ci.yml
git commit -m "Update CI workflow"
git push origin main

```


if you want to stage everything
```
git add .
git commit -m "Update CI workflow, documentation, and test configuration"
git push origin main
```



<img width="753" height="532" alt="GitHub_add_commit_push" src="https://github.com/user-attachments/assets/fa970d97-f5a6-4576-9634-d6d4756e665f" />
<img width="1352" height="362" alt="Run GitHub Actions again" src="https://github.com/user-attachments/assets/132ea3f1-6815-41d7-b309-0f733cb04cb5" />

← Back to [[End-to-End Usage Guide]]
