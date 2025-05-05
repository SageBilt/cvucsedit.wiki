This page gives an overview of the file structure of the Cabinet Vision UCS Editor extension.

# Structure

## extension.ts
This file is the extension entry point and holds the **activate** function which VS Code calls to start the extension.

### activate function
Varies class instances are initialized and custom commands are registered with in this function.
These are as follows.

* An instance of SQLScriptProvider which creates and bridges the UI and database components (see SQLScriptProvider.ts for more details).
* Two individual instances of the LanguageClientWrapper class are initialized for the respective UCS languages (see client.ts for details on the LanguageClientWrapper class).
* The varies **commands** listed in the package.json are registered here.
* FoldingRangeProvider is registered for UCS:M using the CustomLanguageFoldingProvider class (see ucsmFoldingProvider.ts for more details).

## ucsmFoldingProvider.ts

This file contains the CustomLanguageFoldingProvider class which handles the folding (collapse/expand) of control blocks like **If Else Then**.

## SQLScriptProvider.ts

## DatabaseFileSystemProvider.ts

This file contains an instance of the DatabaseFileSystemProvider class which extends/implements a vscode.FileSystemProvider.
The vscode.FileSystemProvider holds all the UCS code as virtual files.
The class contains varies methods for reading, writing and changing states.

## referenceParser.ts

This file contains the referenceParser class which extracting/parsing of references for JavaScript UCS's.
The class uses the babel library to extract 

## SQLConnection.ts

This file contains the SQLConnection class along with varies helper functions.
The SQLConnection class uses a mssql.ConnectionPool to connect to the Cabinet Vision SQL server database.
The key methods in this class are the getPool method which makes the initial connection to the database and the ExecuteStatment method which is used externally to actually fetch data.


## client.ts

This file contains the LanguageClientWrapper class which handles communication from the client to the custom language server (see server.ts).
The LanguageClientWrapper class handles the following.
* Starting of the client
* File events
* Sending of dynamic data (date that is sent to the server after the client has started)
* Custom notifications like updating JS references.



