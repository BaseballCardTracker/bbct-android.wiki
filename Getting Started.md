## Overview
This sections explains the prerequisites and procedures required to start working on the BBCT code.

## Prerequisites
You must download and install the following applications to access and compile the BBCT code:

2. [Git][1]
3. [Java 7 JDK][2]
4. [Eclipse][3]
5. [Android SDK][4]

[1]:http://git-scm.com/
[2]:http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
[3]:http://www.eclipse.org/downloads/
[4]:http://developer.android.com/sdk/index.html?hl=sk

## First steps
After installing the [Prerequisites](#prerequisites),

1. [Create a GitHub account.][5]
2. [Fork][6] the [BBCT repository][7].

[5]:http://github.com
[6]:https://help.github.com/articles/fork-a-repo
[7]:https://github.com/BaseballCardTracker/bbct

## Clone your GitHub repo to a local repository
1. Ensure that you have the git installed on your local system. See [Prerequisites](#prerequisites).
2. Open Git Gui.
3. Click Click Clone Existing Repository.
4. Obtain the source repository URL:
    a. Log into your git hub account.
    b. In HTTPS clone URL, copy the URL.
5. In Source Location, in Git Gui, paste the source repository URL.
6. In Target Location, in Git Gui, define the location of your local repository. **Note**: Ensure that the local repository folder does not already exist.
7. Click Clone to download the BBCT code to the local repository.

## Import the source code into Eclipse
1. Ensure that you have Eclipse and Java installed on your local system.  See [Prerequisites](#prerequisites).
2. Start Eclipse.
3. Open **File** > **Import**
4. In **General**, select **Existing Projects into Workspace** and click **Next**.
5. In **Select root directory**, browse and select the folder on your local system where you [cloned out the BBCT repository](#clone-your-github-repo-to-a-local-repository).
6. Click **Finish**.

## To compile the source code using Eclipse
After following the instructions to [import the source code into Eclipse](#import-the-source-code-into-eclipse).

### Desktop
1. Start Eclipse.
2. In the left navigation pane, in *Package Explorer*, select the **bbct** project.
3. Click the run button from the toolbar or click **Run** > **Run** from the menu.
After successful compilation of the code you can view the **Baseball Card Tracker** application.
