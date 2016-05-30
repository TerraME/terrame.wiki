## Overview

## Jenkins

Jenkins is a continuous integration and continuous delivery platform that increases productivity, building and running software applications continuously, providing easier project changes. Jenkins has written in Java, providing a multi-platform and a huge community support.

### Terminology

* Job is a runnable task that are handled by jenkins.
* Build is a job execution;
* Workspace is a current directory used by a job.
* Node or Slave is a computer that are set up to build projects. Jenkins handles each one node distributing loads to slave.

### Installation

### Configuration

#### 1. Plugins
Plugins aggregate extensibility providing extra features created by third-party developers. There are several plugins available for Jenkins to allow . In order to integrate with GitHub, we must install plugins described below:

* GitHub Plugin - It integrates with GitHub API to provide a communication between Jenkins and GitHub platform.
* GitHub Pull Request Builder - It provides a integration with GitHub pull requests, allowing jenkins to build pull requests and delivery a build status.
* Embeddable Build Status - Plugin responsible for show build status icon. 

#### 2. Security
Jenkins has several security ways to handle and protect user configuration. By default, the Jenkins Dashboard does not have passport security, allowing anonymous user access to configure event delete your jobs.
In this project, we are envisoning to use Matrix Responsiblity View, which provides a user permission table, specifying who can build, configure even read only.

TODO:

#### 3. GitHub
In order to integrate with GitHub, Jenkins uses GitHub API (available in https://developer.github.com/v3/) to authenticate through OAUTH concept to handle incomming operations of GitHub integration. That account should have a personal access token (https://github.com/blog/1509-personal-api-tokens) with specific features to trigger each one of builds and builds responses.
With this purpose, we will create a GitHub account called terrame-bot to guaranteed him to build and to delivery GitHub pull request status.

1. Create a new Github account.
2. Add this new user to the repository with admin privilege;
3. Log in with new account and go to settings;
4. Create a new personal access token
5. Give a name of token and check: repo, admin:org, admin:public_key, admin:repo_hook
6. Copy the generated token and go to Jenkins Dashboard;
7. Click in "Manage Jenkins" and "Configure System";
8. Go to "GitHub Pull Request Builder" section and add a new credential;
  1. In "Kind", select "Secret Text";
  2. In "Secret", paste the generated token;
  3. In "Description", type a description of key: "TerraME Bot Jenkins Token" and confirm.
9. Save settings.


#### 4. Jobs