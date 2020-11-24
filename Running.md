# Running the server

### These are the steps to run the server.

1. Clone the repository on command prompt or bash: `git clone https://github.com/caioavidal/OpenCoreMMO.git`
1. Go to src folder and open NeoServer.sln file on Visual Studio.
1. Set NeoServer.Server.Standalone as startup project
1. Hit F5

Installing the RavenDB

You can download and install RavenDB from this link: https://ravendb.net/download

or running the following docker command on windows: 
`docker run --rm -d -p 8080:8080 -p 38888:38888 -v c:/RavenDb/Data:/opt/RavenDB/Server/RavenData --name RavenDb-WithData -e RAVEN_Setup_Mode=None -e RAVEN_License_Eula_Accepted=true -e RAVEN_Security_UnsecuredAccessAllowed=PrivateNetwork ravendb/ravendb`

After installed you need to import the backup at folder "data"

Just go to the url http://localhost:8080/studio/index.html#databases/tasks/import/file?&database=neoserver and create a database called "neoserver"



Then go to http://localhost:8080/studio/index.html#databases/tasks/import/file?&database=neoserver and import the dump


That is it! Just log in the server with your tibia client 8.6 with acc/pass: **1/1** and server: **127.0.0.1:7171**

**Enjoy ;)**