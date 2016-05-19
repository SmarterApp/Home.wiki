Developer Quickstart Guide
Follow these instructions the first time you set up your machine for Java development. The SmarterApp source was developed primarily using the following tools:
Spring Tool Suite (STS) IDE
Mercurial CM
Maven
Java 7
Tomcat / tcserver 7
On your local machine
Download and install the latest JDK.
Download and install the latest Spring Tool Suite (STS).
If you do not already have a native Mercurial client installed on your machine, install one. Some choices are Selenic's Mercurial, TortoiseHg, Atlassian SourceTree, or any number of others.
Install the Mercurial plugin for Eclipse by opening STS, selecting Help → Eclipse Marketplace, search for Mercurial, find the MercurialEclipse extension, accept/install, and restart STS. Full details on using the plugin within STS or Eclipse are available.
[ optional but strongly recommended ] In order to avoid typing in your credentials every time you perform an action with Mercurial and BitBucket, it's necessary to create and use an SSH keypair and configure BitBucket and Mercurial to use it. * For non-Windows users, follow instructions here. * Windows users, follow these instructions to [Generate an SSH keypair].(https://confluence.atlassian.com/display/BITBUCKET/Set+up+SSH+for+Mercurial).
Connect STS to the remote Mercurial repository by going to File → New → Other… and then choose the Clone Existing Mercurial Repository wizard. Copy the URL (e.g. https://bitbucket.org/sbacoss/corestandards_release)
In STS, go to Project → Properties, select Mercurial, and update the Default commit name as needed. If you're also using TortoiseHg, make the equivalent change in its Settings, under Commit. You will need to do this for each new project you create in STS.
Use your Bitbucket registered username and password for Authentication.
You may need to set up Mercurial defaults at Preferences → Team → Mercurial. Point it to your native Mercurial client if not already done.
Install the latest version of Maven on your PC and point your STS to that installation (rather than using the embedded version of Maven). Maven installation and STS configuration instructions
On Bitbucket.org:
Register as a new user, if you've not already done so.
Contact one of the project admins to add you to the appropriate Developers group.
Go to your Manage Account page (under your avatar), click on SSH Keys under Account Settings, and click on Add Key. Follow the instructions to paste the contents of the ~/.ssh/id_rsa.pub public key file you created earlier into it, and save.