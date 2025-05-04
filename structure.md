This page gives an overview of the file structure of the Cabinet Vision UCS Editor extension.

# Structure

## extension.ts
This file is the extension entry point and holds the **activate** function which VS Code calls to start the extension.

### activate function
Varies class instances are initialized and custom commands are registered with in this function.
These are as follows.

* An instance of SQLScriptProvider which creates and bridges the UI and database components(see SQLScriptProvider.ts for more details).
* Two individual instances of the LanguageClientWrapper class are initialized for the respective UCS languages (see client.ts for details on the LanguageClientWrapper class).
* The varies **commands** listed in the package.json are registered here.
* FoldingRangeProvider is registered for UCS:M using the CustomLanguageFoldingProvider class (see ucsmFoldingProvider.ts for more details).

## ucsmFoldingProvider.ts

This file contains the CustomLanguageFoldingProvider class which handles the folding (collapse/expand) of control blocks like **If Else Then**.

## SQLConnection.ts

## client.ts

This file contains the LanguageClientWrapper class which handles communication from to the custom language server (see server.ts).
The LanguageClientWrapper class handles the following.
* Starting of the client
* File events
* Sending of dynamic data (date that is sent to the server after the client has started)
* Custom notifications like updating JS references.



