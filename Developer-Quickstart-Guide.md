Follow these instructions the first time you set up your machine for Java development. The SmarterApp source was developed primarily using the following tools:

* Spring Tool Suite (STS) IDE
* Maven
* Java 7
* Tomcat / tcserver 7
* GitHub
* Artifactory

#### On your local machine
1. Download and install the latest [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html){:target="_blank"}.

2. Download and install the latest [Spring Tool Suite](http://www.springsource.org/downloads/sts-ggts){:target="_blank"} (STS).
	* You may need to adjust the *STS.ini* file by adding the following in order to launch the IDE:<br>
		`-vm`<br>`<path to your JDK>`
3. If you do not already have a native git client and/or a git client ui installed on your machine, install one.  Some choices are
	* [Latest git version](https://git-scm.com/downloads){:target="_blank"}
	* [GitHub Desktop Client](https://desktop.github.com/){:target="_blank"}
	* [Other git GUI Clients](https://git-scm.com/downloads/guis){:target="_blank"}
4. Install the latest version of Maven on your PC and point your STS to that installation (rather than using the embedded version of Maven).  [Maven installation and STS configuration instructions](https://github.com/SmarterApp/Home/wiki/MavenSTS){:target="_blank"}

#### On GitHub.com:
1. Register as a new user, if you've not already done so.

2. Contact one of the project admins to add you to the appropriate Developers group.

3. Go to your **Settings** page (under your avatar), click on **SSH and GPG Keys** under Personal Settings, and click on **New SSH Key**. Follow the instructions to paste the contents of the `~/.ssh/id_rsa.pub` public key file you created earlier into it, and save.  Instructions are [here](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/){:target="_blank"}.

#### On Artifactory
1. Contact a project admin to add you as a user.  If only exporting artifacts, and READ ONLY account is necessary.  If posting artifacts, a READ/WRITE account is required.

#### Repository Branching
1. Create a fork of the specific repository master branch for development

2. Refresh your fork periodically from the master branch for any code updates

3. When ready, create a pull request to merge your fork back to the master branch.  Smarter Balanced admins will review the code and commit the changes to the master branch.

#### Software Version Numbering
Follow the semantic version numbering [http://semver.org/](http://semver.org/){:target="_blank"}.  This scheme states that:

1. The versions are MAJOR.MINOR.PATCH

2. Increment MAJOR when there is a new feature that has breaking changes or incompatible API changes.

3. Increment MINOR when a new feature is released that is backwards compatible

4. Increment PATCH for bug fixes