Installation / upgrade instructions for Maven in STS
STS includes an embedded version of Maven, which is difficult to upgrade individually. If you have an older version of Maven (3.0.3 or below) in STS, the best (and possibly only) way to upgrade it is to create a local install of Maven on your PC and point STS there. For consistency, please use the latest stable Maven version (3.1.1 or above) found at the Apache Maven project site. See the instructions below to do this:
Mac / Linux
Download the latest version (bin.tar.gz) from The Apache Maven Project download site
Extract the tar ball: sudo tar -xvf ~/Downloads/apache-maven-3.2.3-bin.tar.gz -C /usr/share/java/
Unlink the old maven: cd /usr/share/java; sudo unlink maven
Link to the new Maven: sudo ln -s /usr/share/java/apache-maven-3.2.3 /usr/share/maven
Verify you have the new version: mvn -version
In STS, go to Preferences → Maven → Installations and select "Add", then browse to the location of the new Maven install. This will tell STS to use the new version of Maven.
Windows
Download the latest version (bin.zip) from The Apache Maven Project download site
Extract the zip file into a location on your local drive.
In STS, go to Window → Preferences → Maven → Installations and select "Add", then browse to the location of the new Maven install. This will tell STS to use the new version of Maven.
Go to My Computer → (right-click) → Properties → Advanced Systems Settings → Env Variables and Set/create your MAVEN_HOME environment variable to point to the location to which you extracted Maven.
On this same screen, add %MAVEN_HOME%\bin to the end of your PATH environment variable
On the command line, verify you have the new version: mvn -version