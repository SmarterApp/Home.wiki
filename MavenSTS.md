### Installation / upgrade instructions for Maven in STS
STS includes an embedded version of Maven, which is difficult to upgrade individually.  If you have an older version of Maven (3.0.3 or below) in STS, the best (and possibly only) way to upgrade it is to create a local install of Maven on your PC and point STS there.  For consistency, please use the latest **stable** Maven version (3.1.1 or above) found at the Apache Maven project site. See the instructions below to do this:

#### Mac / Linux
1. Download the latest version (bin.tar.gz) from [The Apache Maven Project download site](http://maven.apache.org/download.cgi)
2. Extract the tar ball: `sudo tar -xvf ~/Downloads/apache-maven-3.2.3-bin.tar.gz -C /usr/share/java/`
3. Unlink the old maven: `cd /usr/share/java; sudo unlink maven`
4. Link to the new Maven: `sudo ln -s /usr/share/java/apache-maven-3.2.3 /usr/share/maven`
5. Verify you have the new version: `mvn -version`
6. In STS, go to **Preferences → Maven → Installations** and select "Add", then browse to the location of the new Maven install.  This will tell STS to use the new version of Maven.

#### Windows
1. Download the latest version (bin.zip) from [The Apache Maven Project download site](http://maven.apache.org/download.cgi)
2. Extract the zip file into a location on your local drive.
3. In STS, go to **Window → Preferences → Maven → Installations** and select "Add", then browse to the location of the new Maven install.  This will tell STS to use the new version of Maven.
4. Go to **My Computer → (right-click) → Properties → Advanced Systems Settings → Env Variables** and Set/create your MAVEN_HOME environment variable to point to the location to which you extracted Maven.
5. On this same screen, add `%MAVEN_HOME%\bin` to the end of your PATH environment variable.
6. On the command line, verify you have the new version: `mvn -version`