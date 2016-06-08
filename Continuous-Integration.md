## Overview
TODO

Current implementation can be viewed in http://www.dpi.inpe.br/jenkins 

**NOTE**
There is a problem with broken static files url in apache. If you are inside INPE DPI network, you can access working implementation in http://jenkins-master.dpi.inpe.br:8080/


## Jenkins

Jenkins is a continuous integration and continuous delivery platform that increases productivity, building and running software applications continuously, providing easier project changes. Jenkins has written in Java, providing a multi-platform and a huge community support.

### Terminology

* **Job** is a runnable task that are handled by jenkins.
* **Build** is a job execution;
* **Workspace** is a current directory used by a job.
* **Node or Slave** is a computer that are set up to build projects. Jenkins handles each one node distributing loads to slave.

### Installation
#### Linux Ubuntu
Jenkins has a auto bash script that add repository where it has a compiled version. Open a terminal and type below commands:
```bash
$ wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
$ sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
$ sudo apt-get update
$ sudo apt-get install jenkins
```
After that, start Jenkins service:
```bash
sudo /etc/init.d/jenkins start
```

#### Mac OS

Go to Jenkins site and download stable .pkg: 

Direct Link: <https://jenkins.io/content/thank-you-downloading-os-x-installer/#stable>

#### Windows

Go to Jenkins site and download stable .exe: 

Direct Link: <https://jenkins.io/content/thank-you-downloading-windows-installer/#stable>

#### Test application
Open a browser and check http://localhost:8080

### Configuration

#### 1. Plugins
Plugins aggregate extensibility providing extra features created by third-party developers. There are several plugins available for Jenkins to allow . In order to integrate with GitHub, we must install plugins described below:

* GitHub Plugin - It integrates with GitHub API to provide a communication between Jenkins and GitHub platform.  The current version installed is 2.4.4;
* GitHub Pull Request Builder - It provides a integration with GitHub pull requests, allowing jenkins to build pull requests and delivery a build status. The current version installed is 1.32.3;
* Embeddable Build Status - Plugin responsible for show build status icon. The current version installed is 1.9
* AnsiColor - Plugin that adds support ANSI escape sequences, including color to Console Output. The current version installed is 0.4.2.

#### 2. Security
Jenkins has several security ways to handle and protect user configuration. By default, the Jenkins Dashboard does not have passport security, allowing anonymous user access to configure event delete your jobs.
In this project, we are envisoning to use Matrix Responsiblity View, which provides a user permission table, specifying who can build, configure even read only.

Anonymous - Overall reading;

TODO:

#### 3. GitHub
In order to integrate with GitHub, Jenkins uses GitHub API (available in https://developer.github.com/v3/) to authenticate through OAUTH concept to handle incomming operations of GitHub integration. That account should have a personal access token (https://github.com/blog/1509-personal-api-tokens) with specific features to trigger each one of builds and builds responses.
With this purpose, we will create a GitHub account called terrame-bot to build and to delivery GitHub pull request status.

1. Create a new Github account.
2. Add this new user to the repository with admin privilege;
3. Log in with new account and go to settings;
4. Create a new personal access token
5. Give a name of token and check: repo, admin:org, admin:public_key, admin:repo_hook
6. Copy the generated token and go to Jenkins Dashboard;
7. Go to Jenkins Dashboard and click in "Credentials" and again in "Global Credentials (unrestricted)";
8. Click in "Add credentials" e fill out the form:
  1. In "Kind", select "Secret Text";
  2. In "Secret", paste the generated token;
  3. In "Description", type a description of key: "TerraME Bot Jenkins Token" and confirm.
  4. Save settings.
9. Go To Jenkins Dashboard and click "Manage Jenkins" and then "Configure System";
10. Under "GitHub" section (Check if does not exists same configuration created before):
  1. click in "Add new GitHub Server";
  2. Fill out "API URL" as "https://api.github.com"
  3. Select credentials created before (step 8).
  4. Mark "Manage hooks" and click in "Test connection" to check if connection is valid.
11. Under "GitHub Pull Request Builder":
  1. Click in "Add" to create new server configuration. This is a global configuration that determines how to connect in GitHub API through this plugin.
  2. In "GitHub Server API URL", fill out "https://api.github.com";
  3. In "Credentials", select the credential created before (Step 8);
  4. You can validate connection, clicking in "Test Credential", marking "Test basic connection to GitHub" and then "Connect to API".
  5. Add description of global integration. i.e: "Jenkins - TerraME"
  6. Save settings.

Now, go to Job that will integrate with GitHub platform and configure:

1. In "Source Code Management", mark "Git" and add repository URL. i.e https://github.com/TerraME/terrame.git. It is not necessary select a credential if you are using https
  1. In "Branch Specifier (blank for 'any')", type "${sha1}". It tells to Jenkins that will check last commit from tree list given from GitHub. 
2. In "Advanced" button:
  1. Type "name" as "origin";
  2. In "Refspec", type "`+refs/pull/*:refs/remotes/origin/pr/*`". This refspec determines how Jenkins will trigger the job through GitHub refspec system. See more in https://git-scm.com/book/be/v2/Git-Internals-The-Refspec.
2. In "Build Triggers", mark GitHub Pull Request Builder:
  1. In "GitHub API credentials", select the credential created before and confirm;
  2. Click in "Advanced" and check "Use github hooks for build triggering" to true;
  3. Click in "Trigger Setup" and select "Update commit status during build".
  4. In "Commit Status Context", type "build". It will be a tittle of GitHub tasks waiting.

Now, we must configure a URL for Jenkins receive Github requests. Whenever a change is made in repository, GitHub can send change details via Http POST method. 

1. Go to GitHub project and click in Settings
2. In "Webhooks & Services", add a new service "Jenkins GitHub plugin". Type a Jenkins hook url: http://www.dpi.inpe.br/jenkins/github-webhook/ and confirm.
3. Add new WebHook with same POST url:
  1. Payload URL: http://www.dpi.inpe.br/jenkins/github-webhook/
  2. Content type: application/json
  3. Which events would you like to trigger this webhook?: Just the push event.
  4. Mark as Active and confirm.

**Note**
Once you configured Jenkins for building Pull Requests, the option "Build Now" in interface will not work.

#### 4. Creating new node
1. Go to Jenkins Dashboard and click in "Manage Jenkins";
2. Click in "Manage Nodes" and click "New Node";
3. Type a name and select "Dumb Slave".
4. Insert a number of executors - Number of jobs jenkins can perform;
5. Set remote repository folds. (folder where sources code can be found) (/home/jenkins/build-projects)
6. Give a host and credential. Jenkins connects via SSH, and confirm


#### 5. Jobs
To make Jenkins working with TerraME for building and running application tests, we should separate them into specific jobs: a semantics analysis of code, a build job and test job. It will provides to GitHub a easily way for representing jenkins feedback’s.
Follow below commands to create a new job for TerraME:

##### 5.1. Semantics Analysis
* Go to Dashboard;
* New Item;
* Give a name TerraME-Semantics-Analysis and select Free-style project;
* Fill out github project.
* In Source Management, select GitHub and type Project GitHub URL;
* In GitHub Pull Request Builder, click in Advanced and fill name as origin and refspec as "+refs/pull/*:refs/remotes/origin/pr/*". This refspec identifies how Jenkins will trigger build. In this case, whatever new pull request will be built.
* In Build Steps, we should configure in two steps:
  * First of all, select GitHub pending status. It will reply a feedback to GitHub describing that there is a task running;
  * Add the Build STEP (TODO)
* After all, we should response to GitHub the finished job with error or success.

##### 5.2. Build
TODO:

##### 5.3. Test
TODO:


## Extra tools

### LuaCheck

#### Installation

#### Configuration

TODO: ~~
Luacheck uses a configuration file
Description: http://luacheck.readthedocs.io/en/stable/module.html
Config file: http://luacheck.readthedocs.io/en/stable/config.html

### Google Style Guide: Cpplint
TODO: