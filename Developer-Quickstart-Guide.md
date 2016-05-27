## Developer Quickstart Guide
Follow these instructions the first time you set up your machine for Java development. The SmarterApp source was developed primarily using the following tools:

* Spring Tool Suite (STS) IDE
* Mercurial CM
* Maven
* Java 7
* Tomcat / tcserver 7

#### On your local machine
1. Download and install the latest [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html).
2. Download and install the latest [Spring Tool Suite](http://www.springsource.org/downloads/sts-ggts) (STS).
3. If you do not already have a native Mercurial client installed on your machine, install one.  Some choices are
   * [Selenic's Mercurial](http://mercurial.selenic.com/)
   * [TortoiseHg](http://tortoisehg.bitbucket.org/)
   * [Atlassian SourceTree](http://www.sourcetreeapp.com/)
   * [others](http://mercurial.selenic.com/wiki/OtherTools)
4. Install the Mercurial plugin for Eclipse by opening STS, selecting **Help → Eclipse Marketplace**, search for *Mercurial*, find the *MercurialEclipse* extension, accept/install, and restart STS.  Full details on using the plugin within STS or Eclipse are [available](http://aragost.com/mercurial/eclipse/).
5. [optional but strongly recommended] In order to avoid typing in your credentials every time you perform an action with Mercurial and BitBucket, it's necessary to create and use an SSH keypair and configure BitBucket and Mercurial to use it. 
   * For non-Windows users, follow instructions [here](https://confluence.atlassian.com/pages/viewpage.action?pageId=270827678) 
   * Windows users, follow these instructions to [Generate an SSH keypair](https://confluence.atlassian.com/display/BITBUCKET/Set+up+SSH+for+Mercurial).
6. Connect STS to the remote Mercurial repository by going to **File → New → Other…** and then choose the *Clone Existing Mercurial Repository* wizard. Copy the URL (e.g. https://bitbucket.org/sbacoss/corestandards_release)
7. In STS, go to **Project → Properties**, select *Mercurial*, and update the *Default commit name* as needed.  If you're also using **TortoiseHg**, make the equivalent change in its Settings, under *Commit*. **You will need to do this for each new project you create in STS.**
8. Use your Bitbucket registered username and password for Authentication.
9. You may need to set up Mercurial defaults at **Preferences → Team → Mercurial**.  Point it to your native Mercurial client if not already done.
10. Install the latest version of Maven on your PC and point your STS to that installation (rather than using the embedded version of Maven).  [Maven installation and STS configuration instructions](https://bitbucket.org/sbacoss/home/wiki/MavenSTS)

#### On Bitbucket.org:
1. Register as a new user, if you've not already done so.
2. Contact one of the project admins to add you to the appropriate Developers group.
3. Go to your **Manage Account** page (under your avatar), click on **SSH Keys** under Account Settings, and click on **Add Key**. Follow the instructions to paste the contents of the `~/.ssh/id_rsa.pub` public key file you created earlier into it, and save.