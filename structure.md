This page gives an overview of the file structure of the Cabinet Vision UCS Editor extension.

# Structure

## extension.ts
This file is the extension entry point and holds the **activate** function which VS Code calls to start the extension.

### activate function
Varies class instances are initialized and custom commands are registered with in this function.

Two individual instances of the LanguageClientWrapper class are initialized for the respective UCS languages (see client.ts for details on the LanguageClientWrapper class).

The varies **commands** listed in the package.json are registered here.

Also, a FoldingRangeProvider is registered for UCS:M using the CustomLanguageFoldingProvider class (see ucsmFoldingProvider.ts for more details).


