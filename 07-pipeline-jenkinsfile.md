# Lecture 07 – Pipeline Job and Jenkinsfile

> Goal: Write the pipeline as code instead of Freestyle (this is what real companies use).

---

## 1. Why Pipeline?
- The whole build flow lives in one file (`Jenkinsfile`) → saved in git, with history
- Stages are visible (Checkout → Build → Test → Deploy)
- Different stages can run on different nodes

---

## 2. First Pipeline (script in the Jenkins UI)

New Item → `first-pipeline` → **Pipeline** → OK → in **Pipeline script** at the bottom:

```groovy
pipeline {
    agent { label 'agent1' }          // node from Lecture 02

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
    }

    parameters {
        string(name: 'NAME', defaultValue: 'Shubham', description: 'Your name')
    }

    stages {
        stage('Hello') {
            steps {
                echo "Hello ${params.NAME}"
                sh 'hostname && pwd'
            }
        }
        stage('Write file') {
            steps {
                sh '''
                  echo "Pipeline build $BUILD_NUMBER - $(date)" >> /home/ec2-user/jenkins-agent/hello.txt
                  tail -5 /home/ec2-user/jenkins-agent/hello.txt
                '''
            }
        }
    }

    post {
        success { echo 'Build passed' }
        failure { echo 'Build failed' }
    }
}
```

Save → Build Now → boxes appear in the **Stage View**.

> `timestamps()` needs the Timestamper plugin (included in suggested plugins).

---

## 3. Jenkinsfile from a git repo (Pipeline from SCM)

Create a `Jenkinsfile` in the root of your GitHub repo:

```groovy
pipeline {
    agent { label 'agent1' }

    triggers {
        githubPush()                   // webhook from Lecture 06
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm           // clone the same repo the Jenkinsfile came from
            }
        }
        stage('Build') {
            steps {
                sh 'git log -1 --oneline; ls -la'
            }
        }
        stage('Test') {
            steps {
                sh 'echo "Tests run here"'
            }
        }
    }
}
```

Jenkins job:
New Item → `pipeline-from-git` → Pipeline → **Pipeline** section:
- Definition: **Pipeline script from SCM**
- SCM: Git → Repo URL + `github-creds`
- Branch: `*/main`
- Script Path: `Jenkinsfile`

Save → Build Now once (so the trigger gets registered) → now every push builds automatically.

---

## 4. Different stages, different nodes (multi-region)

```groovy
pipeline {
    agent none
    stages {
        stage('Mumbai agent') {
            agent { label 'agent1' }
            steps { sh 'hostname' }
        }
        stage('USA agent') {
            agent { label 'usa' }      // from Lecture 03
            steps { sh 'hostname' }
        }
    }
}
```

---

## 5. Using a credential in a pipeline

```groovy
withCredentials([usernamePassword(credentialsId: 'github-creds',
                                  usernameVariable: 'GH_USER',
                                  passwordVariable: 'GH_TOKEN')]) {
    sh 'echo "User is $GH_USER"'   // token shows as **** in the log
}
```

> Tip: Every pipeline job has a **Pipeline Syntax** link on the left → pick from dropdowns and it generates the code for you.

---

## ✅ Lecture 07 Checklist
- [ ] `first-pipeline` ran from a UI script
- [ ] `Jenkinsfile` in the repo, `pipeline-from-git` runs on push
- [ ] Two stages ran on two different nodes

⬅️ [Lecture 06](06-git-with-plugin-webhook.md) | ➡️ [Lecture 08 – Troubleshooting & Cost](08-troubleshooting-and-cost.md)
