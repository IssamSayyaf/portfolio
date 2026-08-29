---
title: Jenkins — check locally, then push
date: 2026-08-29
tags: [ci, jenkins, python, testing]
excerpt: The loop that keeps CI useful — run the same checks locally that Jenkins will run, stage deliberately, push a branch, and open the pull request only when the build is green. With the pipelines for an algorithm project and for an ML one.
draft: false
---

The professional loop on a Python or TinyML project is short:

```text
Edit code → check locally → commit to a branch → push
→ Jenkins runs the same checks → open a pull request when it is green
```

One rule holds it together: **Jenkins confirms your local checks, it is not
where basic errors are discovered.** A build that goes red on a missing import
has cost the whole team a round trip that you could have caught in four
seconds.

This assumes Git Bash on Windows and a Linux Jenkins agent, which is the usual
mismatch. Substitute your own repository and job names.

## What runs where

| Place | Purpose | What runs |
| --- | --- | --- |
| Your laptop | fast feedback while developing | `pytest`, formatting, config checks |
| The Git branch | versioned code for review | your commits and the `Jenkinsfile` |
| The Jenkins agent | a reproducible independent check | clean environment, install, tests, reports |

Keep personal paths — a `C:\dev\...` checkout, a mounted data share — out of the
`Jenkinsfile`. The agent is a clean Linux workspace and knows none of them.

## One-time local setup

From the repository root, with the project's virtual environment active:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt
```

If the project has no development requirements file yet:

```bash
python -m pip install pytest pytest-cov
```

Then confirm the tools are the ones you think they are:

```bash
git status
python --version
python -m pytest --version
```

## Before every commit

Start with the tests for what you changed:

```bash
python -m pytest tests/test_changed_module.py -v
```

then the fast suite:

```bash
python -m pytest -m "not slow" -v
```

and, before a pull request:

```bash
python -m pytest --cov=your_package --cov-report=term-missing
```

For an audio or IMU project the default suite must run on tiny synthetic
signals, small JSON or YAML fixtures and temporary folders. It must **not**
require a recordings database, a network share, or real hardware — those are
exactly the things the agent does not have.

### Checking the Jenkinsfile itself

At minimum, look at what Git will send:

```bash
git diff -- Jenkinsfile
```

If you have a Jenkins account and an API token, the declarative syntax can be
validated without starting a build:

```bash
curl -X POST \
  --user "$JENKINS_USER:$JENKINS_API_TOKEN" \
  -F "jenkinsfile=<Jenkinsfile" \
  "$JENKINS_URL/pipeline-model-converter/validate"
```

## Review what is about to go in

```bash
git branch --show-current
git status
git diff
```

Stage deliberately — name the files rather than sweeping the tree:

```bash
git add Jenkinsfile tests/test_audio.py src/your_package/audio.py
```

Then read the staged version, which is the exact content of the commit:

```bash
git diff --staged
```

If something is staged by mistake:

```bash
git restore --staged path/to/file
```

## Commit on a feature branch

Check you are not on the default branch:

```bash
git branch --show-current
git switch -c feature/add-jenkins-tests
```

Commit once the local tests pass:

```bash
git commit -m "Add Jenkins pipeline and fast tests"
git log -1 --oneline
git status
```

`git status` should report a clean working tree.

## Push

The first push links the local branch to the remote:

```bash
git push -u origin feature/add-jenkins-tests
```

after which `git push` is enough. Open the pull request from the feature branch
— not directly onto the default branch.

## What Jenkins does next

The forge sends a webhook, Jenkins finds the `Jenkinsfile` on your branch and
runs its stages on a clean agent:

```mermaid
flowchart TD
    Checkout["Checkout branch"] --> Env["Create Python environment"]
    Env --> Install["Install locked dev dependencies"]
    Install --> Test["Run pytest"]
    Test --> Report["Publish test report"]
    Report --> Status["Green or red status on the pull request"]
```

A first `Jenkinsfile` can be this small:

```groovy
pipeline {
    agent any

    stages {
        stage('Setup') {
            steps {
                sh '''
                    python -m venv .venv
                    . .venv/bin/activate
                    python -m pip install --upgrade pip
                    python -m pip install -r requirements-dev.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    . .venv/bin/activate
                    python -m pytest -m "not slow" -v
                '''
            }
        }
    }
}
```

> Those are Linux shell commands, even though you develop in Git Bash on
> Windows. The agent is where they run.

## Driving Jenkins from the terminal

Set the connection once per shell session:

```bash
export JENKINS_URL="https://jenkins.your-company.com"
export JENKINS_USER="your.username"
export JENKINS_API_TOKEN="your-api-token"
```

Fetch the CLI once:

```bash
curl -O "$JENKINS_URL/jnlpJars/jenkins-cli.jar"
```

List what you can see:

```bash
java -jar jenkins-cli.jar -s "$JENKINS_URL" \
  -auth "$JENKINS_USER:$JENKINS_API_TOKEN" -webSocket list-jobs
```

Start a branch job and block until it finishes:

```bash
java -jar jenkins-cli.jar -s "$JENKINS_URL" \
  -auth "$JENKINS_USER:$JENKINS_API_TOKEN" -webSocket \
  build "your-job/feature%2Fadd-jenkins-tests" -s -v
```

The `%2F` is a URL-encoded slash: a branch job's path contains the branch name.
Find the real path with `list-jobs` rather than guessing it.

## When Jenkins fails and local passes

Read the **first** real error in the console log, not the last. The usual
causes:

| Failure | Why local passed | Fix |
| --- | --- | --- |
| `ModuleNotFoundError` | your environment had an extra package installed | add it to `requirements-dev.txt` or the project dependencies |
| File or path not found | the code uses a Windows path or a mounted share | use repository-relative paths and test fixtures |
| Permission denied | the agent runs as a different user | ask the administrator for access; never hard-code credentials |
| Flaky test | random seed, wall-clock time, network, shared resource | fix the seed, mock the service, remove the shared state |
| Shell command error | Git Bash and the Linux agent differ | test in a container, or write the command for Linux |

Then repeat the loop — fix, run locally, stage, commit, push.

## The daily checklist

```bash
# 1. where am I, and what changed
git branch --show-current
git status

# 2. local quality gate
python -m pytest -m "not slow" -v

# 3. stage precisely, then read it
git add <files>
git diff --staged

# 4. commit and push
git commit -m "Clear description of the change"
git push

# 5. wait for green, then open or update the pull request
```

## Habits worth keeping

- The `Jenkinsfile`, the tests and the dependency files all live in Git.
- Tokens, passwords, hardware keys and internal paths do not.
- Fast tests run locally before every commit.
- Jenkins runs the same command in a clean environment.
- A red build is information, not an obstacle to route around.

## A pipeline for an algorithm project

For DSP, IMU or data-processing work, where the question is correctness:

```groovy
pipeline {
  agent any
  stages {
    stage('Install') { steps { sh 'python -m pip install -r requirements-dev.txt' } }
    stage('Unit tests') { steps { sh 'python -m pytest tests/unit -v --junitxml=reports/unit.xml' } }
    stage('Integration tests') { steps { sh 'python -m pytest tests/integration -v --junitxml=reports/integration.xml' } }
  }
  post { always { junit 'reports/*.xml' } }
}
```

Test the filters, the feature extraction, the config parsing and the edge cases
against small fixed inputs. A change is accepted when the algorithm produces the
expected output *and* everything that worked before still works.

## A pipeline for an ML project

Here the split that matters is cheap checks versus expensive training:

```groovy
pipeline {
  agent any
  stages {
    stage('Install') { steps { sh 'python -m pip install -r requirements-dev.txt' } }
    stage('Fast ML checks') { steps { sh 'python -m pytest -m "not slow" -v --junitxml=reports/fast.xml' } }
    stage('Tiny model smoke test') { steps { sh 'python scripts/train.py --config configs/ci_small.yaml' } }
    stage('Evaluate') { steps { sh 'python scripts/evaluate.py --model artifacts/model.tflite --config configs/ci_small.yaml' } }
  }
  post {
    always {
      junit 'reports/*.xml'
      archiveArtifacts artifacts: 'artifacts/**', fingerprint: true
    }
  }
}
```

`configs/ci_small.yaml` uses a fixed seed and a tiny synthetic or calibrated
dataset — enough to prove the pipeline runs end to end and produces a model
file, not to prove the model is good. Nothing retrains on the full sensor
database for a pull request. Full dataset generation, real training and
hardware-in-the-loop evaluation belong in a nightly or release pipeline.

Archive the model, the metrics, the configuration and the Git commit that
produced them. Do not archive raw continuous sensor recordings — the artifact
store is not a data lake, and a build that uploads gigabytes per run will be
turned off by somebody within a month.
