**Gather File Information** : .NET CORE 2 MVC API

The goal for this api is to work with devops release structures. Files are not always moved to the servers and need to be checked. We currently do this manually with Beyond Compare. The API is to automate the process.

The API will save the Server Name, and File information (FullName, Size, Hash) on the server.
Once the secondary server has completed compying the information to the DB, there will be a comparison ran on the DB and sent back to the release manager.