## Overview

Continuous Integration (CI) is a development practice that requires developers to integrate code into a shared repository several times a day. With GitHub, the developers can integrate their changes through _Pull Requests_. Every time you make a new commit and send it to a Pull Request, a continuous integration server attempts to build, to test and to execute the entire product to guaranteed the changes made in pull works properly. Integrating regularly, you can detect errors quickly, and to trace ways to solve them easily.

Current implementation can be viewed in http://www.dpi.inpe.br/jenkins 

## Jenkins

Jenkins is a continuous integration and continuous delivery platform that increases productivity, building and running software applications continuously, providing easier project changes. Jenkins has written in Java, providing a multi-platform and a huge community support.

### Terminology

* **Job** is a runnable task that are handled by jenkins.
* **Build** is a job execution;
* **Workspace** is a current directory used by a job.
* **Node or Slave** is a computer that are set up to build projects. Jenkins handles each one node distributing loads to slave.
* **Pipeline** is a work-flow of a project. In Jenkins, you can set a pipeline project in order to determine each stage of continuous integration process.

### Requirements
* **Jenkins - 2.2.2**;
* **SSH Server** (Unix Slaves communication);
* **Git**;
* **.NetFramework 3.5** (Windows slave only).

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

## Configuration

### 1. Plugins
Plugins aggregate extensibility providing extra features created by third-party developers. There are several plugins available for Jenkins provided by huge Jenkins community. In order to integrate with GitHub, we must install plugins described below:

* **GitHub Plugin** - It integrates with GitHub API to provide a communication between Jenkins and GitHub platform.  The current version installed is 2.4.4;
* **GitHub Pull Request Builder** - It provides a integration with GitHub pull requests, allowing Jenkins to build pull requests and delivery a build status. The current version installed is 1.32.3;
* **Embeddable Build Status** - Plugin responsible for show build status icon. The current version installed is 1.9
* **AnsiColor** - Plugin that adds support ANSI escape sequences, including color to Console Output. The current version installed is 0.4.2.
* **Xvfb plugin** - It enables emulate a graphical interface. It is necessary in order to run TerraME tests;
* **EnvInject Plugin** - It enables to export variables to using in build context.
* **Publish over SSH** - It enables to send files through SSH communication. It will be used to deploy TerraME installers in open domain.

### 2. Security
Jenkins has several security ways to handle and protect user configuration. By default, the Jenkins Dashboard does not have passport security, defining anonymous user as Administrator access.
In this project, we are envisioning to use Matrix Responsibility View, which provides a user permission table, specifying who can build, configure even read only.

```
Adminstrator - Admin
Anonymous - Overall reading;
```

#### 2.1 How to configure matrix of responsibility
To enable Matrix Responsibility View as default security mode in Jenkins follow below steps:

- Go To Jenkins Dashboard and click in **Manage Jenkins**;
- Click in **Configure Global Security**;
- Check **Enable security** to `true`:
  - In **TCP port for JNLP slave agents** leave as **Random**;
  - Under **Access Control**, **Security Realm**, check `true` to **Jenkins’ own user database** and mark to `false` in **Allow users to sign up** if would not like to sign up new users.
  - Under **Authorization**, mark **Matrix-based security**. (be aware in the next steps). By default, Jenkins has a anonymous user that can manage everything. You must un-mark all checkboxes and check only **Overall - Read**. Now, you should create a root account to manage jenkins.
    * In **User/group to add**, fill out a new user: **root**;
    * Check option **Administer** in **Overall** section.
  - (Optional) In **Markup Formatter**, change **Plain text** to **Raw HTML** to enable Jenkins render html within job description. It may be useful for display direct property as github pull request link.
  - Save settings.

Once it configured, you will be redirected to login page. Fill out user and Jenkins will redirect to dashboard to you type a password.

#### 2.2 Reset security

If you are setting Jenkins security and an exception occurs, Jenkins may lock you out. That is, you will not able to log in. To reset Jenkins security you need go to $JENKINS_HOME (_/var/lib/jenkins_) and follow that commands:

- Edit `config.xml` in `$JENKINS_HOME`
- Remove all elements `authorizationStrategy` and `securityRealm`;
- In ```<useSecurity>true</useSecurity>```, replace `true` to `false`.
- Restart Jenkins: ```sudo service jenkins restart```

See more in [Jenkins Disable Security](https://wiki.jenkins-ci.org/display/JENKINS/Disable+security)

### 3. GitHub
In order to integrate with GitHub, Jenkins uses GitHub API available in https://developer.github.com/v3/) to authenticate through OAUTH concept to handle incomming operations of GitHub integration. In this way, a account is required to use this concept. The account should have a personal access token (https://github.com/blog/1509-personal-api-tokens) with specific features to trigger each one of builds and builds responses.
With this purpose, we will create a GitHub account called `terrame-bot` to build and to delivery GitHub pull request status.

- Create a new Github account: **terrame-bot**.
- Add this new user to the repository with **admin privilege**;
- Log in with new account and go to settings;
- Create a new personal access token:
  * Give a name of token and check: `repo`, `admin:org`, `admin:public_key`, `admin:repo_hook`
  * Copy the generated token and go to Jenkins Dashboard;
- Go to Jenkins Dashboard and click in **Credentials** and again in **Global Credentials (unrestricted)**;
- Click in **Add credentials** e fill out the form:
  - In **Kind**, select **Secret Text**;
  - In **Secret**, paste the generated token;
  - In **Description**, type a description of key: **TerraME Bot Jenkins Token** and confirm.
  - Save settings.
- Go To Jenkins Dashboard and click **Manage Jenkins** and then **Configure System**;
- Under **GitHub** section (Check if does not exists same configuration created before):
  - click in **Add new GitHub Server**;
  - Fill out **API URL** as **https://api.github.com**;
  - Select credentials created before (step 8).
  - Mark **Manage hooks** and click in **Test connection** to check if connection is valid.
- Under **GitHub Pull Request Builder**:
  - Click in **Add** to create new server configuration. This is a global configuration that determines how to connect in GitHub API through this plugin.
  - In **GitHub Server API URL**, fill out **https://api.github.com**;
  - In **Credentials**, select the credential created before (Step 8);
  - You can validate connection, clicking in **Test Credential**, marking **Test basic connection to GitHub** and then **Connect to API**.
  - Add description of global integration. i.e: **Jenkins - TerraME**
  - Save settings.


Now, we must configure a URL for Jenkins receive GitHub requests. Whenever a change is made in repository, GitHub can send change details via HTTP POST method. 

- Go to GitHub project and click in **Settings**
- In **Webhooks & Services**, add a new service **Jenkins GitHub plugin**. Type a Jenkins hook url: **http://www.dpi.inpe.br/jenkins/github-webhook/** and confirm.
- Add new WebHook with same POST URL:
  - Payload URL: **http://www.dpi.inpe.br/jenkins/github-webhook/**
  - Content type: **application/json**
  - Which events would you like to trigger this webhook?: Just the push event.
  - Mark as Active and confirm.

### 4. Nodes

#### 4.1 Creating new node for Linux and Mac OSX environments

As Linux and Mac OSX are Unix-based, they provides a native SSH connection, turning out a easily integration with Jenkins.

- Go to Jenkins Dashboard and click in **Manage Jenkins**;
- Click in **Manage Nodes** and click **New Node**;
- Type a name as **slave-ubuntu-14.04** and select **Dumb Slave**.
- Insert a number of executors - Number of jobs jenkins can perform;
- Set remote repository folders (folder where sources code can be found): 
  * **/home/jenkins/build-projects** for Linux environment;
  * **/Users/jenkins/MyDevel/build-ci** for Mac OSX environment
- Give a host and credential. Jenkins connects via SSH, and confirm.

#### 4.2. Creating new node for Windows environment

As Windows does not provide a native SSH connection, we must use another way to communicate. The Jenkins developers recommend to use Java Communication since it works properly than third parties SSH software. Make sure you have **java >= 7** installed. In order to configure, follow the below steps:

- Go to Jenkins Dashboard and click in **Manage Jenkins**;
- Click in **Manage Nodes** and click **New Node**;
- Type a name as **slave-windows-10** and select **Dumb Slave**.
- Insert a number of executors: **2**;
- Set remote repository folders: **C:\MyBuilds**;
- In **Label** type **windows-10**;
- In **Launch Method**, select **Launch agent via Java Web Start**:
  * Click in **Advanced** and select **Tunnel connection through** with Windows Machine IP
- Save settings.

After that, we must access Windows machine, go to Jenkins Dashboard and Download the `java-agent.jar` available in Nodes page. Once downloaded, execute it and click in **Install as a Windows Service**.

### 5. Jobs
To make Jenkins working with TerraME for building and running application tests, we should separate them into specific jobs or Pipeline stages: 
  - Code check (cppcheck);
  - Build Dependency (TerraLib);
  - Build TerraME;
  - Code analysis of packages (Base/TerraLib);
  - Doc generation (Base/TerraLib);
  - Unittest (Base/TerraLib);
  - Installer.

It will provides to GitHub a easily way for representing jenkins feedback’s.
Before jobs creation, we adopted a pattern for job name in order to group and to identify easily. The pattern is jobName-**task**-**environment**, where:
  * **environment** represents which Operational System will execute: `linux-ubuntu-14.04`, `mac-el-captain`, `windows-10`;
  * **task** Represents what will execute: `build`, `unittest`, `test-execution`, `doc` etc.

Follow below commands to create a new job for TerraME:

#### 5.1. Syntax and semantics check
- Go to Dashboard and click in **New Item**:
  - Give a name of job: **terrame-syntaxcheck-cpp-linux-ubuntu-14.04**;
  - Select **Free-style project**;
- Fill out **GitHub project**.
- In **Source Code Management**, mark **Git** option and add repository ```https://github.com/TerraME/terrame.git```. It is not necessary select a credential if you are using https.
  - In **Branch Specifier (blank for 'any')**, type **${sha1}**. It tells to Jenkins that will check last commit from tree list given from GitHub. 
  - In **Advanced** button:
    * Type **name** as **origin**;
    * In **Refspec**, type **`+refs/pull/*:refs/remotes/origin/pr/*`**. This _refspec_ determines how Jenkins will trigger the job through GitHub refspec system. See more in https://git-scm.com/book/be/v2/Git-Internals-The-Refspec.
- In **Build Triggers**, mark **GitHub Pull Request Builder**:
  - In **GitHub API credentials**, select the credential created before and confirm;
  - Click in **Advanced**:
    * Check **Use github hooks for build triggering** to true;
    * Check **Build every pull request automatically without asking** to true.
  - Click in **Trigger Setup** and select **Update commit status during build**.
  - In **Commit Status Context** defines:
    * Title: ```C++ Syntax```;
    * Build Url: ```$BUILD_URL/consoleFull```
- In **Build Steps** section:
  - Click in **Add build step** and select **Execute Shell** and paste below commands in text area:

  ```
  python /home/jenkins/Programs/cpplint/cpplint.py --filter=-whitespace/comments,-whitespace/tab,-whitespace/indent,-whitespace/braces,-build/namespaces,-build/header_guard,-whitespace/line_length,-readability/casting,-runtime/references,-build/include,-runtime/printf,-whitespace/newline,-runtime/explicit,-whitespace/parens,-runtime/int,-runtime/threadsafe --extensions=c,h,cpp `find src/ -name *.h -o -name *.c*` 
  ```
- In **Post build actions**:
  - Configure **Trigger parameterized builds on other projects** in order to trigger job **terrame-build** passing current commit hash (to build terrame on isolate directory) and Pull request RefSpec to fetch changes.
    * In **Projects to build**, type **terrame-terralib-build-ENVIROMENT**;
    * In **Trigger when build is**, select **Complete (Always)** since code analysis does not affect build condition;
    * Click in **Add parameters** and select **Predefined** using following script:

    ```bash
    CURRENT_GIT_COMMIT=${ghprbActualCommit} # It contains the PR sha1 hash
    PULL_REQUEST=${sha1} # It contains the refspec (remotes/origin/pr/PullRequestID)
    ```
  - Configure to Jenkins send email from build result code. The recipients will receive a direct link to Build Status in Jenkins Dashboard (Optional).
    * Select **E-mail Notification** in **Add post-build actions**;
    * Type recipients: **terrame.bot@gmail.com** (Use white-space separator for extra receivers).
    * Mark true the **Send e-mail for every unstable build**

- Save settings

**Note**
Once you configured Jenkins for building Pull Requests, the option **Build Now** in interface will not work since it depends JSON sent by GitHub.


#### 5.2. Build

##### 5.2.1. TerraLib

A TerraLib build must run after [CppCheck](#51-syntax-and-semantics-check) both in success and failure step.

- Go to dashboard and click in _Create Item_;
- Type a name _terrame-terralib-build-**enviroment**;
- Fill out _GitHub project_ with **https://gitlab.dpi.inpe.br/rodrigo.avancini/terralib.git**;
- In **Source Code Management**, mark **Git** option and add the repository URL: ```https://github.com/TerraME/terrame.git```:
  - In **Branch Specifier (blank for 'any')**, type **release-5.1**;
- In **Build Environment**, select **Inject environment variables to the build process** and in **Properties Content** type:
```bash
_TERRALIB_3RDPARTY_DIR=/home/jenkins/MyDevel/terralib5/3rdparty/libs/
_TERRALIB_INSTALL_PATH=/home/jenkins/MyDevel/terralib5/build-cmake-terrame/terralib-fork-install
_TERRALIB_OUT_DIR=$WORKSPACE/solution/build
_TERRALIB_GIT_DIR=$WORKSPACE
```
- In **Build Steps** add **Add step to condition** and select **Execute Shell** and paste below commands in text area:
```bash
set +e # forcing to shell does not exit immediatly

STATUS_NAME="Linux TerraLib Compilation"
# Status URL
TARGET_URL="$BUILD_URL/consoleFull"
/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$STATUS_NAME" "pending" "$TARGET_URL" "Build running."

# Clone terrame and set PR refspec
git clone https://github.com/terrame/terrame.git > /dev/null

cd terrame
git fetch --tags --progress https://github.com/TerraME/terrame.git +refs/pull/*:refs/remotes/origin/pr/* > /dev/null
git rev-parse $CURRENT_GIT_COMMIT
git config core.sparsecheckout
git checkout -f $CURRENT_GIT_COMMIT
git rev-list $CURRENT_GIT_COMMIT > /dev/null
cd ..

cp terrame/build/scripts/linux/terralib-conf.* .

# Removing TerraLib Mod Binding Lua in order to re-generate folder if there is
rm -rf $_TERRALIB_OUT_DIR/terralib_mod_binding_lua

./terralib-conf.sh
RESULT=$?

# Sending build status feedback to GitHub
/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$STATUS_NAME" "$GITHUB_STATUS" "$TARGET_URL" "$GITHUB_DESCRIPTION"

exit $RESULT
```
- In **Post build actions**:
  - Configure **Trigger parameterized builds on other projects** in order to trigger job **terrame-build-environment** passing current commit hash (to build terrame on isolate directory), Pull request RefSpec to fetch changes.
    * In **Projects to build**, type **terrame-build-ENVIROMENT**;
    * In **Trigger when build is**, select **Stable** TerraME is not able to run any test without a built directory.
    * Click in **Add parameters** and select **Predefined** using following script:
```bash
CURRENT_GIT_COMMIT=$CURRENT_GIT_COMMIT
PULL_REQUEST=$PULL_REQUEST
TERRALIB_PATH=$_TERRALIB_INSTALL_PATH
```

##### 5.2.2. TerraME Build

A TerraME build must run after [Build TerraLib](#521-terralib) but only in stable builds.

- Go to dashboard and click in _Create Item_;
- Type a name _terrame-build-**enviroment**;
- Fill out _GitHub project_ with **https://github.com/terrame/terrame**;
- In **Source Code Management**, mark **Git** option and add the repository URL: ```https://github.com/TerraME/terrame.git```:
  - In **Branch Specifier (blank for 'any')**, type **${CURRENT_GIT_COMMIT}**; (Retrieved from syntax check)
  - In **Advanced** button:
    * Type **name** as **origin**;
    * In **Refspec**, type **`+refs/pull/*:refs/remotes/origin/pr/*`**;
- In **Build Environment**, select **Inject environment variables to the build process** and in **Properties Content** type:
```bash
_TERRALIB_3RDPARTY_DIR=/home/jenkins/MyDevel/terralib5/3rdparty/libs/
_TERRAME_DEPENDS_DIR=/home/jenkins/MyDevel/terrame/3rdparty/install/
_TERRALIB_MODULES_DIR=$TERRALIB_PATH
_QT5_DIR=/usr/lib/x86_64-linux-gnu/cmake/Qt5
_TERRAME_INSTALL_PATH=/home/jenkins/Documents/$GIT_COMMIT/install
_TERRAME_OUT_DIR=/home/jenkins/Documents/$GIT_COMMIT/build
_TERRAME_GIT_DIR=$WORKSPACE
```
- In **Build Steps** add **Add step to condition** and select **Execute Shell** and paste below commands in text area:

```bash
set +e # forcing to shell does not exit immediatly
cp build/scripts/linux/terrame-conf.* .

export _TERRAME_CREATE_INSTALLER=OFF
export _TERRAME_BUILD_AS_BUNDLE=OFF
STATUS_CONTEXT="Linux Compilation"

# Send pending status
/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$STATUS_CONTEXT" "pending" "$BUILD_URL/consoleFull" "Build running."

./terrame-conf.sh

if [ ! $RESULT -eq 0 ]; then
  # remove dirs
  rm -rf $_TERRAME_INSTALL_PATH $_TERRAME_OUT_DIR
fi

/home/jenkins/Configs/terrame/status/send.sh ${CURRENT_GIT_COMMIT} "$STATUS_CONTEXT" "$GITHUB_STATUS" "$BUILD_URL/consoleFull" "$GITHUB_DESCRIPTION"
exit $RESULT
```

**Note** 
The file ```/home/jenkins/Configs/terrame/status/send.sh``` sends status to GitHub using REST API v3.

- In **Post build actions**:
  - Configure **Trigger parameterized builds on other projects** in order to trigger job **terrame-doc-terralib** passing current commit hash and Pull request RefSpec to fetch changes.
    * In **Projects to build**, type **terrame-unittest-base-ENVIROMENT**;
    * In **Trigger when build is**, select **Stable**;
    * Click in **Add parameters** and select **Predefined** using following script:

    ```bash
    CURRENT_GIT_COMMIT=$CURRENT_GIT_COMMIT
    PULL_REQUEST=$PULL_REQUEST
    ```


#### 5.3. Doc generation

##### 5.3.1 Documentation of package TerraLib

A TerraME Documentation of TerraLib base runs after [Build Step](#522-terrame-build) doc generation independent of build status.

- Go to dashboard and click in _Create Item_;
- Type a name _terrame-doc-terralib-**enviroment**;
- In **Build Steps** add **Add step to condition** and select **Execute Shell** and paste below commands in text area:


```bash
set +e
GITHUB_CONTEXT="Documentation of package terralib"
GITHUB_STATUS="pending"
GITHUB_DESCRIPTION="Running."
TARGET_URL=$BUILD_URL/consoleFull
LOG_FOLDER=$TERRAME_PATH/../test
# Sending pending status
/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "$GITHUB_STATUS" "$TARGET_URL" "$GITHUB_DESCRIPTION"

# Exporting terrame vars
export TME_PATH="$TERRAME_PATH/bin"
export PATH=$PATH:$TME_PATH
export LD_LIBRARY_PATH=$TME_PATH

mkdir $LOG_FOLDER
cd $LOG_FOLDER

echo "
lines = true
examples = false
" > test.lua

cp /home/jenkins/Configs/terrame/tests/files/config.lua .

terrame -version
terrame -color -package terralib -projects 2> /dev/null
terrame -color -package terralib -doc 2> /dev/null
RESULT=$?

rm -rf .terrame*

if [ $RESULT -eq 0 ]; then
  GITHUB_STATUS="success"
  GITHUB_DESCRIPTION="Tests executed successfully"
elif [ $RESULT -eq 255 ]; then
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT or more errors found"
else
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT tests failed"
fi

/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "$GITHUB_STATUS" "$TARGET_URL" "$GITHUB_DESCRIPTION"

exit $RESULT
```

##### 5.3.2 Documentation of package base

A TerraME Documentation of package base runs after TerraLib doc generation independent of build status.

- Go to dashboard and click in _Create Item_;
- Type a name _terrame-doc-base-**enviroment**;
- In **Build Steps** add **Add step to condition** and select **Execute Shell** and paste below commands in text area:

```bash
set +e
GITHUB_CONTEXT="Documentation of package base"
GITHUB_STATUS="pending"
GITHUB_DESCRIPTION="Running."
TARGET_URL=$BUILD_URL/consoleFull
LOG_FOLDER=$TERRAME_PATH/../test
# Sending pending status
/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "$GITHUB_STATUS" "$TARGET_URL" "$GITHUB_DESCRIPTION"

# Exporting terrame vars
export TME_PATH="$TERRAME_PATH/bin"
export PATH=$PATH:$TME_PATH
export LD_LIBRARY_PATH=$TME_PATH

cd $LOG_FOLDER

terrame -version

terrame -color -doc 2> /dev/null
RESULT=$?
rm -rf .terrame*

if [ $RESULT -eq 0 ]; then
  GITHUB_STATUS="success"
  GITHUB_DESCRIPTION="Tests executed successfully"
elif [ $RESULT -eq 255 ]; then
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT or more errors found"
else
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT tests failed"
fi

/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "$GITHUB_STATUS" "$TARGET_URL" "$GITHUB_DESCRIPTION"

exit $RESULT
```

- In **Post build actions**:
  - Configure **Trigger parameterized builds on other projects** in order to trigger job **terrame-unittest-base** passing current commit hash and Pull request RefSpec to fetch changes.
    * In **Projects to build**, type **terrame-unittest-base-ENVIROMENT**;
    * In **Trigger when build is**, select **complete**;
    * Click in **Add parameters** and select **Predefined** using following script:

    ```bash
    CURRENT_GIT_COMMIT=$CURRENT_GIT_COMMIT
    PULL_REQUEST=$PULL_REQUEST
    ```


#### 5.4. UnitTest

See [Testing section](../developing#Testing) for further details. This tests requires a file `test.lua` with tests settings. In Continuous Integration tests, the configuration is:
```lua
examples = false
time = true
```

##### 5.4.1 Functional test of package base

A TerraME Functional Test of package base must run only if builds succeed. Otherwise, jenkins will not be able to call terrame executable.

- Go to dashboard and click in _Create Item_;
- Type a name _terrame-unittest-base-**enviroment**;
- In **Build Steps** add **Add step to condition** and select **Execute Shell** and paste below commands in text area:

```bash
GITHUB_CONTEXT="Functional test of package base"
TARGET_URL="$BUILD_URL/consoleFull"
LOG_FOLDER=$TERRAME_PATH/../test

export TME_PATH="$TERRAME_PATH/bin"
export PATH=$PATH:$TME_PATH
export LD_LIBRARY_PATH=$TME_PATH

cd $LOG_FOLDER

/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "pending" "$TARGET_URL" "Running tests."

terrame -version
terrame -color -test test.lua 2> /dev/null
RESULT=$?

if [ $RESULT -eq 0 ]; then
  GITHUB_STATUS="success"
  GITHUB_DESCRIPTION="Tests executed successfully"
elif [ $RESULT -eq 255 ]; then
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT or more errors found"
else
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT tests failed"
fi

rm -rf .terrame*

/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "$GITHUB_STATUS" "$TARGET_URL" "$GITHUB_DESCRIPTION"
```

**Note** 
The file ```/home/jenkins/Configs/terrame/status/send.sh``` sends status to GitHub using REST API v3.

- In **Post build actions**:
  - Configure **Trigger parameterized builds on other projects** in order to trigger job **terrame-unittest-terralib** passing current commit hash (to build terrame on isolate directory) and Pull request RefSpec to fetch changes.
    * In **Projects to build**, type **terrame-unittest-terralib-ENVIROMENT**;
    * In **Trigger when build is**, select **Stable** TerraME is not able to run any test without a built directory.
    * Click in **Add parameters** and select **Predefined** using following script:

    ```bash
    CURRENT_GIT_COMMIT=$CURRENT_GIT_COMMIT
    PULL_REQUEST=$PULL_REQUEST
    ```


##### 5.4.2. Functional test of package terralib

A TerraME Functional Test of package terralib after [Functional Test of Package Base](#541-functional-test-of-package-base), independent of build status.

- Go to dashboard and click in _Create Item_;
- Type a name _terrame-unittest-terralib-**enviroment**;
- In **Build Steps** add **Add step to condition** and select **Execute Shell** and paste below commands in text area:

```bash
set +e
GITHUB_CONTEXT="Functional test of package terralib"
TARGET_URL="$BUILD_URL/consoleFull"
LOG_FOLDER=$TERRAME_PATH/../test

export TME_PATH="$TERRAME_PATH/bin"
export PATH=$PATH:$TME_PATH
export LD_LIBRARY_PATH=$TME_PATH

cd $LOG_FOLDER

/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "pending" "$TARGET_URL" "Running tests."

terrame -version
terrame -color -package terralib -test test.lua 2> /dev/null
RESULT=$?

if [ $RESULT -eq 0 ]; then
  GITHUB_STATUS="success"
  GITHUB_DESCRIPTION="Tests executed successfully"
elif [ $RESULT -eq 255 ]; then
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT or more errors found"
else
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT tests failed"
fi

rm -rf .terrame*

/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "$GITHUB_STATUS" "$TARGET_URL" "$GITHUB_DESCRIPTION"

exit $RESULT
```


#### 5.5. Execution Test

A TerraME Functional Execution Test must run after unittests, independent of build status.

- Go to dashboard and click in _Create Item_;
- Type a name _terrame-test-execution-terralib-**enviroment**;
- In **Build Steps** add **Add step to condition** and select **Execute Shell** and paste below commands in text area:
- In **Source Code Management**, mark **Git** option and add the repository URL: ```https://github.com/TerraME/terrame.git```:
  - In **Branch Specifier (blank for 'any')**, type **${CURRENT_GIT_COMMIT}**;
  - In **Advanced** button:
    * Type **name** as **origin**;
    * In **Refspec**, type **`+refs/pull/*:refs/remotes/origin/pr/*`**;

```bash
set +e

#/home/jenkins/Configs/terrame/tests/execution/execute-github.sh ${CURRENT_GIT_COMMIT} $BUILD_URL $(pwd)
TARGET_URL="$BUILD_URL/consoleFull"
JOB_DIR="$WORKSPACE"
BUILD_DIR="/home/jenkins/Documents/$CURRENT_GIT_COMMIT"
TEST_DIR="$BUILD_DIR/test"
GITHUB_CONTEXT="Execution Test"

# send "pending" status
/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "pending" "$TARGET_URL" "Running tests."
# Copying git/test files
cp -r $WORKSPACE/test/* $TEST_DIR
cd $TEST_DIR

export TME_PATH="$BUILD_DIR/install/bin"
export PATH=$PATH:$TME_PATH
export LD_LIBRARY_PATH=$TME_PATH

terrame -version
terrame -color run.lua 2> /dev/null
# Retrieving Execution exit code
RESULT=$?

if [ $RESULT -eq 0 ]; then
  GITHUB_STATUS="success"
  GITHUB_DESCRIPTION="Tests executed successfully"
elif [ $RESULT -eq 255 ]; then
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT or more errors found"
else
  GITHUB_STATUS="failure"
  GITHUB_DESCRIPTION="$RESULT tests failed"
fi

# Sending Built Status to GitHub
/home/jenkins/Configs/terrame/status/send.sh $CURRENT_GIT_COMMIT "$GITHUB_CONTEXT" "$GITHUB_STATUS" "$TARGET_URL" "$GITHUB_DESCRIPTION"

# Removing built dir
rm -rf $BUILD_DIR

# Returning appropriate exit code
exit $RESULT
```


#### 5.6. Repository Test

The TerraME repository test must not be integrated with GitHub.

- Go to dashboard and click in _Create Item_;
- Type a name _terrame-repository-test-terralib-**enviroment**;
- In **Build Steps** add **Add step to condition** and select **Execute Shell** and paste below commands in text area:
- In **Source Code Management**, mark **Git** option and add the repository URL: ```https://github.com/TerraME/terrame.git```:
  - In **Branch Specifier (blank for 'any')**, type **${CURRENT_GIT_COMMIT}**;
  - In **Advanced** button:
    * Type **name** as **origin**;
    * In **Refspec**, type **`+refs/pull/*:refs/remotes/origin/pr/*`**;

```bash
set +e # forcing to shell does not exit immediately

export TME_PATH="$TERRAME_PATH/bin"
export PATH=$PATH:$TME_PATH
export LD_LIBRARY_PATH=$TME_PATH

cd repository

terrame -version

terrame -color test.lua 2> /dev/null

RESULT=$?

rm -rf .terrame*

exit $RESULT
```


#### 5.7. Installer (daily)
After TerraME workflow execution (build/doc and test). You must generate a installer of source code and provide to user. Currently, the daily installers are available in [TerraME Installers](http://www.dpi.inpe.br/jenkins-data/terrame/installers)
- Go to dashboard and click in _Create Item_;
- Type a name _terrame-installer-**enviroment**;
- Fill out _GitHub project_ with **https://github.com/terrame/terrame**;
- In **Source Code Management**, mark **Git** option and add the repository URL: ```https://github.com/TerraME/terrame.git```:
  - In **Branch Specifier (blank for 'any')**, type **master**;
  - In **Additional Behaviours**, select **Wipe out repository and force clone**. It is important since we need a clean workspace in order to generate a safe installer.
- In **Build Environment**, select **Inject environment variables to the build process** and in **Properties Content** type:
```bash
_TERRALIB_3RDPARTY_DIR=/home/jenkins/MyDevel/terralib5/3rdparty/libs
_TERRAME_DEPENDS_DIR=/home/jenkins/MyDevel/terrame/3rdparty/install
_TERRALIB_MODULES_DIR=$TERRALIB_PATH
_QT5_DIR=/usr/lib/x86_64-linux-gnu/cmake/Qt5
_TERRAME_INSTALL_PATH=$WORKSPACE/solution/install
_TERRAME_OUT_DIR=$WORKSPACE/solution/build
_TERRAME_GIT_DIR=$WORKSPACE
_TERRAME_CREATE_INSTALLER=ON
_TERRAME_BUILD_AS_BUNDLE=OFF
```
- In **Build Steps** add **Add step to condition**:
  - Select **Execute Shell** and paste below commands in text area:

```bash
set +e # forcing to shell does not exit immediatly
# Copying TerraME build scripts from repository
cp build/scripts/linux/terrame-conf.* .

cp -rap $TERRAME_PATH/bin/packages/base/doc $_TERRAME_GIT_DIR/packages/base/doc
cp -rap $TERRAME_PATH/bin/packages/terralib/doc $_TERRAME_GIT_DIR/packages/terralib/doc

# Executing TerraME build script
./terrame-conf.sh

exit $?
```
  - Add new **step to condition** and select **CMake/CPack/CTest execution**:
    * In **Tool**, type `CPack`;
    * In **CMake installation**, type `In Search path` (Since on Linux Enviroment, CPack is already in PATH);
    * In **Working Directory**, type `solution/build`;
    * In **Arguments**, type:

    ```bash
    -G TGZ
    -C Release
    --config ./CPackConfig.cmake
    ```
  - Add new **step to condition** and select **Execute shell** with following code:

  ```bash
  cd solution/build
  rm -f ~/Public/terrame/installers/*.tar.gz
  mv terrame*.tar.gz ~/Public/terrame/installers/
  ```


### 6. Demonstration

#### 6.1. TerraME CI Integration

The currently implementation is running only on Linux Environments due hardware resources limitation. The other machines `windows` and `mac` does not have much computational resources turning out impractical implementation in Pull Request Continuous integration. Note that *Repository Tests* is not tested in Continuous Integration since it is slow. It is usually executed in daily builds. 

| Task            | Linux |
|---|---|
| dependencies   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-terralib-build-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-terralib-build-linux-ubuntu-14.04/lastBuild/consoleFull) |
| cpp-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-syntaxcheck-cpp-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-syntaxcheck-cpp-linux-ubuntu-14.04/lastBuild/consoleFull) |
| compile   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-build-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-build-linux-ubuntu-14.04/lastBuild/consoleFull) |
| base-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-code-analysis-base-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-code-analysis-base-linux-ubuntu-14.04/lastBuild/consoleFull) |
| base-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-unittest-base-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-unittest-base-linux-ubuntu-14.04/lastBuild/consoleFull) |
| base-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-doc-base-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-doc-base-linux-ubuntu-14.04/lastBuild/consoleFull) |
| terralib-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-code-analysis-terralib-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-code-analysis-terralib-linux-ubuntu-14.04/lastBuild/consoleFull) |
| terralib-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-unittest-terralib-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-unittest-terralib-linux-ubuntu-14.04/lastBuild/consoleFull) |
| terralib-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-doc-terralib-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-doc-terralib-linux-ubuntu-14.04/lastBuild/consoleFull) |
| execution-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-test-execution-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-test-execution-linux-ubuntu-14.04/lastBuild/consoleFull) |

#### 6.2. Daily builds

The daily builds represents the same build type executed on multiple operational systems. It is necessary in order to guaranteed software stability on different environments due TerraME is cross-platform. It was scheduled on 02:00 PM. A installer is created after TerraME tests execution. The installer can be downloaded from http://www.dpi.inpe.br/jenkins-data/terrame/installers/·
Basically, they are different jobs with similar configuration, except with setting file (test.lua) that contains extra options like `examples = true`, `time = true` and so on that requires additional time in execution.

| Task            | Windows | Linux | Mac |
|---|---|---|---|
| dependencies   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-terralib-build-windows-10">](http://www.dpi.inpe.br/jenkins/job/terrame-terralib-build-windows-10/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-terralib-build-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-terralib-build-linux-ubuntu-14.04/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-terralib-build-mac-el-captain">](http://www.dpi.inpe.br/jenkins/job/terrame-terralib-build-mac-el-captain/lastBuild/consoleFull)|
| cpp-check       |  | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-syntaxcheck-cpp-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-syntaxcheck-cpp-linux-ubuntu-14.04/lastBuild/consoleFull) | |
| compile         | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-build-windows-10">](http://www.dpi.inpe.br/jenkins/job/terrame-build-windows-10/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-build-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-build-linux-ubuntu-14.04/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-build-mac-el-captain">](http://www.dpi.inpe.br/jenkins/job/terrame-build-mac-el-captain/lastBuild/consoleFull)|
| base-check       |  | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-code-analysis-base-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-code-analysis-base-linux-ubuntu-14.04/lastBuild/consoleFull) | |
| base-test       | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-unittest-base-windows-10">](http://www.dpi.inpe.br/jenkins/job/terrame-unittest-base-windows-10/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-unittest-base-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-unittest-base-linux-ubuntu-14.04/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-unittest-base-mac-el-captain">](http://www.dpi.inpe.br/jenkins/job/terrame-unittest-base-mac-el-captain/lastBuild/consoleFull) |
| base-doc        | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-doc-base-windows-10">](http://www.dpi.inpe.br/jenkins/job/terrame-doc-base-windows-10/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-doc-base-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-doc-base-linux-ubuntu-14.04/lastBuild/consoleFull)| [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-doc-base-mac-el-captain">](http://www.dpi.inpe.br/jenkins/job/terrame-doc-base-mac-el-captain/lastBuild/consoleFull)|
| terralib-check       |  | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-code-analysis-terralib-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-code-analysis-terralib-linux-ubuntu-14.04/lastBuild/consoleFull) | |
| terralib-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-unittest-terralib-windows-10">](http://www.dpi.inpe.br/jenkins/job/terrame-unittest-terralib-windows-10/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-unittest-terralib-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-unittest-terralib-linux-ubuntu-14.04/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-unittest-terralib-mac-el-captain">](http://www.dpi.inpe.br/jenkins/job/terrame-unittest-terralib-mac-el-captain/lastBuild/consoleFull) |
| terralib-doc    |[<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-doc-terralib-windows-10">](http://www.dpi.inpe.br/jenkins/job/terrame-doc-terralib-windows-10/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-doc-terralib-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-doc-terralib-linux-ubuntu-14.04/lastBuild/consoleFull)| [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-doc-terralib-mac-el-captain">](http://www.dpi.inpe.br/jenkins/job/terrame-doc-terralib-mac-el-captain/lastBuild/consoleFull)|
| execution-test  | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-test-execution-windows-10">](http://www.dpi.inpe.br/jenkins/job/terrame-test-execution-windows-10/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-test-execution-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-test-execution-linux-ubuntu-14.04/lastBuild/consoleFull)| [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-test-execution-mac-el-captain">](http://www.dpi.inpe.br/jenkins/job/terrame-test-execution-mac-el-captain/lastBuild/consoleFull) |
| repository-test | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-repository-test-windows-10">](http://www.dpi.inpe.br/jenkins/job/terrame-repository-test-windows-10/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-repository-test-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-repository-test-linux-ubuntu-14.04/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-repository-test-mac-el-captain">](http://www.dpi.inpe.br/jenkins/job/terrame-repository-test-mac-el-captain/lastBuild/consoleFull)|
| installer | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-installer-windows-10">](http://www.dpi.inpe.br/jenkins/job/terrame-installer-windows-10/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-installer-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-installer-linux-ubuntu-14.04/lastBuild/consoleFull) | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-installer-mac-el-captain">](http://www.dpi.inpe.br/jenkins/job/terrame-installer-mac-el-captain/lastBuild/consoleFull) |

**Note** that some build tasks is not required for all environments due it represents only a code inspection

#### 6.3. TerraME CI Packages

The currently implementation is running only on Linux Environments due same reasons as TerraME CI. The packages are tested using last TerraME daily build. Jenkins only performs: 
  * Code inspection;
  * Doc generation;
  * Unittest.

| Task | Linux |
|------|-------|
| ca-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-ca-code-analysis-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-ca-code-analysis-linux-ubuntu-14.04/lastBuild/consoleFull) |
| ca-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-ca-unittest-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-ca-unittest-linux-ubuntu-14.04/lastBuild/consoleFull) |
| ca-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-ca-doc-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-ca-doc-linux-ubuntu-14.04/lastBuild/consoleFull) |
| calibration-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-calibration-code-analysis-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-calibration-code-analysis-linux-ubuntu-14.04/lastBuild/consoleFull) |
| calibration-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-calibration-unittest-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-calibration-unittest-linux-ubuntu-14.04/lastBuild/consoleFull) |
| calibration-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-calibration-doc-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-calibration-doc-linux-ubuntu-14.04/lastBuild/consoleFull) |
| ca-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-ca-code-analysis-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-ca-code-analysis-linux-ubuntu-14.04/lastBuild/consoleFull) |
| ca-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-ca-unittest-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-ca-unittest-linux-ubuntu-14.04/lastBuild/consoleFull) |
| ca-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-ca-doc-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-ca-doc-linux-ubuntu-14.04/lastBuild/consoleFull) |
| gpm-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-gpm-code-analysis-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-gpm-code-analysis-linux-ubuntu-14.04/lastBuild/consoleFull) |
| gpm-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-gpm-unittest-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-gpm-unittest-linux-ubuntu-14.04/lastBuild/consoleFull) |
| gpm-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-gpm-doc-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-gpm-doc-linux-ubuntu-14.04/lastBuild/consoleFull) |
| logo-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-logo-code-analysis-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-logo-code-analysis-linux-ubuntu-14.04/lastBuild/consoleFull) |
| logo-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-logo-unittest-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-logo-unittest-linux-ubuntu-14.04/lastBuild/consoleFull) |
| logo-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-logo-doc-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-logo-doc-linux-ubuntu-14.04/lastBuild/consoleFull) |
| publish-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-publish-code-analysis-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-publish-code-analysis-linux-ubuntu-14.04/lastBuild/consoleFull) |
| publish-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-publish-unittest-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-publish-unittest-linux-ubuntu-14.04/lastBuild/consoleFull) |
| publish-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-publish-doc-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-publish-doc-linux-ubuntu-14.04/lastBuild/consoleFull) |
| rstats-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-rstats-code-analysis-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-rstats-code-analysis-linux-ubuntu-14.04/lastBuild/consoleFull) |
| rstats-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-rstats-unittest-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-rstats-unittest-linux-ubuntu-14.04/lastBuild/consoleFull) |
| rstats-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-rstats-doc-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-rstats-doc-linux-ubuntu-14.04/lastBuild/consoleFull) |
| sci-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-sci-code-analysis-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-sci-code-analysis-linux-ubuntu-14.04/lastBuild/consoleFull) |
| sci-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-sci-unittest-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-sci-unittest-linux-ubuntu-14.04/lastBuild/consoleFull) |
| sci-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-sci-doc-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-sci-doc-linux-ubuntu-14.04/lastBuild/consoleFull) |
| sysdyn-check   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-sysdyn-code-analysis-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-sysdyn-code-analysis-linux-ubuntu-14.04/lastBuild/consoleFull) |
| sysdyn-test   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-sysdyn-unittest-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-sysdyn-unittest-linux-ubuntu-14.04/lastBuild/consoleFull) |
| sysdyn-doc   | [<img src="http://www.dpi.inpe.br/jenkins/buildStatus/icon?job=terrame-ci-sysdyn-doc-linux-ubuntu-14.04">](http://www.dpi.inpe.br/jenkins/job/terrame-ci-sysdyn-doc-linux-ubuntu-14.04/lastBuild/consoleFull) |

## Extra tools

### Cpplint
Cpplint is an automated checker to make sure C++ files follows Google's C++ style guide. [Google Style Guide](https://google.github.io/styleguide/cppguide.html). See more in [Official Google Style guide Cpplint](https://github.com/google/styleguide/tree/gh-pages/cpplint)

#### Installation
In order to install cpplint is too simple. Just clone repository.
```
git clone https://github.com/google/styleguide.git
cd styleguide/cpplint
```

#### Configuration
##### Modifying to retrieve errors
In cpplint.py, look for:
```python
sys.exit(_cpplint_state.error_count > 0)
```
Replace to:
```python
sys.exit(_cpplint_state.error_count if _cpplint_state.error_count < 255 else 255)
```

### Bash scripts
#### GitHub Statuses Notification

It notifies GitHub interface with Build Job information. Remember to put _ACCESS_TOKEN_ in this file. In order to generate a new one, follow steps in Section 3.

Usage: ./send.sh COMMIT_HASH STATUS_CONTEXT STATUS JOB_URL STATUS_DESCRIPTION

- **COMMIT_HASH** - Represents a GitHub Pull Request commit sha1;
- **STATUS_CONTEXT** - Represents GitHub Status Name. It will be shown on GitHub PRs.
- **JOB_URL** - Represents Jenkins Build URL. When pass this parameter, use _$BUILD_URL_.
- **STATUS_DESCRIPTION** - Represents a extra description of Status.

```bash
#!/bin/bash

# usage: ./send.sh COMMIT_HASH STATUS_CONTEXT STATUS JOB_URL STATUS_DESCRIPTION

# Github initial status
GITHUB_STATUS="$3"
# GitHub current commit
GITHUB_COMMIT=$1
# GitHub description status
GITHUB_DESCRIPTION=$5
# Status Context: The display name
GITHUB_CONTEXT=$2
# Current Jenkins URL
JENKINS_URL=$4
# TerraME Bot Token
ACCESS_TOKEN="PutPrivateTokenHere"

JSON="{\"state\": \"$GITHUB_STATUS\", \"target_url\": \"$JENKINS_URL\", \"description\": \"$GITHUB_DESCRIPTION\", \"context\": \"$GITHUB_CONTEXT\"}"

# A common function to notify GitHub
function request() {
  curl --silent -H "Content-Type: application/json" -X POST -d "$1" https://api.github.com/repos/terrame/terrame/statuses/$2?access_token=$3 > /dev/null
}
# Sending Request
request "$JSON" "$GITHUB_COMMIT" "$ACCESS_TOKEN"
```

