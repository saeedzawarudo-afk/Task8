# Task 8 — Simple Java Maven Build in Jenkins (Freestyle)

**Purpose:** Build a tiny Java app using **Jenkins + Maven** to understand basic CI.  
**Outcome:** A Freestyle job that checks out your repo and runs `mvn clean package` → **BUILD SUCCESS**.

---

## Project layout
```
hello-java-maven/
└─ src/main/java/com/example/HelloWorld.java
└─ pom.xml
```

### Run locally (optional)
```bash
cd hello-java-maven
mvn -v
mvn clean package
java -cp target/hello-1.0.0.jar com.example.HelloWorld
```

---

## Jenkins (Docker) on your VM

> If you already have Jenkins running on port 8080, keep using it. Otherwise, start a new container on **8090** to avoid clashes.

### 1) Open port 8090 in Azure (Why: reach Jenkins UI)
```bash
az vm open-port -g rg-task3-linux -n vm-task3-linux --port 8090 --priority 1014
```

### 2) Start Jenkins LTS (Why: run Jenkins with minimal setup)
```bash
docker run -d --name jenkins   -p 8090:8080 -p 50000:50000   -v jenkins_home:/var/jenkins_home   jenkins/jenkins:lts
```

Wait ~30–60s. Get the admin password:
```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Open `http://<VM_PUBLIC_IP>:8090`, paste the password, **Install suggested plugins**, create admin user.

### 3) Configure Maven (Why: let Jenkins download Maven itself)
- Jenkins UI → **Manage Jenkins → Tools → Maven installations**  
  - **Add Maven** → Name: `Maven_3_9_6` → check **Install automatically** → Save.  
  (Jenkins will download Maven when the job runs.)

---

## Create the Freestyle Job

### 4) New Item (Why: define how Jenkins builds this repo)
- Click **New Item** → Name: `task8-hello-java-maven` → **Freestyle project** → OK.

### 5) Source Code Management (Why: pull your repo)
- Choose **Git**  
- **Repository URL:** `https://github.com/saeedzawarudo-afk/Task8.git`  
  (Public repo → no credentials needed.)

### 6) Build Environment (optional)
- Tick **Provide Node & Maven tool installations** if your Jenkins shows it.

### 7) Build (Why: run Maven goals)
- Add build step **Invoke top-level Maven targets**  
  - **Maven Version:** `Maven_3_9_6`  
  - **Goals:** `clean package`  
  - **Root POM:** `hello-java-maven/pom.xml`

Save.

### 8) Build Now (Why: execute)
- Click **Build Now**.  
- Open **Console Output** → verify **BUILD SUCCESS**.

**Artifacts:** `hello-java-maven/target/hello-1.0.0.jar`

---

## Screenshots to capture
1. Jenkins **job configuration** (Git URL + Maven step)  
2. **Console Output** with **BUILD SUCCESS**  
3. (Optional) Job **Workspace** or **Artifacts**

---

## Troubleshooting
- **“Could not find remote ref refs/heads/master”** → your repo’s default is `main`. In job config, set **Branch Specifier** to `*/main`.
- **Maven not found** → Check **Manage Jenkins → Tools** and select the Maven you created.
- **JDK issues** → Jenkins LTS includes a JDK; we compile targeting 11 via the Maven compiler plugin.

---

## Repo structure (what to push)
```
Task8/
├─ hello-java-maven/
│  ├─ src/main/java/com/example/HelloWorld.java
│  ├─ pom.xml
├─ README.md   # this file (task steps)
└─ .gitignore
```
