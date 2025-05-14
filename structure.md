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

## CustomLookupTree.ts

This file contains two classes for handling the UCS lists UI elements.
The first is the CustomTreeItem which extends/implements a vscode.TreeItem. Each instance of a CustomTreeItem acts as a link between the UI tree component and the associated UCS.
The second is the LookupTreeDataProvider which implements a vscode.TreeDataProvider<CustomTreeItem>.
This is parent object of the CustomTreeItem's and represents a UCS list.
This contains varies methods for managing each UCS list and it's associated tree items. For example, getting each item or filtering the list.

## DatabaseFileSystemProvider.ts

This file contains the DatabaseFileSystemProvider class which extends/implements a vscode.FileSystemProvider.
The vscode.FileSystemProvider holds all the UCS code as virtual files.
The class contains varies methods for reading, writing and changing states.

## referenceParser.ts

This file contains the referenceParser class for extracting/parsing of references for JavaScript UCS's.
The class uses the babel library to extract JavaScript library classes with their associated public methods and properties.
The referenceParser class also handles call expressions to the JavaScript library classes which it stores as references for access later by the LanguageClientWrapper class to be sent to the language server.

The referenceParser class also handles variable assignments to CVAsmManaged objects and stored them as references for access later by the LanguageClientWrapper class to be sent to the language server.

## SQLConnection.ts

This file contains the SQLConnection class along with varies helper functions.
The SQLConnection class uses a mssql.ConnectionPool to connect to the Cabinet Vision SQL server database.
The key methods in this class are the getPool method which makes the initial connection to the database and the ExecuteStatement method which is used externally to actually fetch data.

## SQLScriptProvider.ts 

This is the main data handling class which incorporates many of the different elements that make the up the extension. These include the Database connection (SQLConnection.ts), the DatabaseFileSystemProvider (which holds the UCS code in a virtual file system), the referenceParser and the LookupTreeDataProvider instances (UI UCS list components).
This class is directly initialized by the extension and holds the following.
* Extension commands
* Language handler (used for setting the correct language when a UCS is opened).
* Adding and updating JavaScript references.
* Opening a UCS
* Saving a UCS
* Loading Dynamic data from the Cabinet Vision SQL database (to be sent to the language server after the extension has loaded).

## interfaces.ts

This file holds interface structures which are used throughout the extension.

## jsonDocCreator.ts

This file holds varies functions for generating the system.json file as required. The system.json contains all the Cabinet Vision classes, constants, objects and parameters that are listed in the Cabinet Vision help files. The system.json file is referenced by the language server as an integral part of it's capabilities.

The generateSystemVariables function passes the a plain text version of the parameters from the help files and formats it into a JSON structure. It also includes predefined JSON structures like functions, types, special objects and classes into the system.json file.
This are generated as required by un-commentating the first line "initializeSystemJson();" in the activate function in the extension.ts file.


## client.ts

This file contains the LanguageClientWrapper class which handles communication from the client to the custom language server (see server.ts).
The LanguageClientWrapper class handles the following.
* Starting of the client
* File events
* Sending of dynamic data (date that is sent to the server after the client has started)
* Custom notifications like updating UCS:JS references.

**Note :** each LanguageClientWrapper instances creates an output channel which can be used for debugging the language server from the output window in VS Code.

## server.ts

This file holds the LanguageServer class and also initializes an instance which is automatically started when the extension starts.
The LanguageServer handles the completion provider, hover provider, definitions and references (see capabilities in initialize method) for each supported language. It also handles validation (error checking) for the UCS:M language. 

To achieve this the LanguageServer class implements instances of ucsmLanguageHandler, ucsjsLanguageHandler & ucsmValidation classes. Each of the LanguageHandler classes add the above capabilities respective to the specific language. The ucsmValidation class handles syntax validation (error checking) for the UCS:M language.

LanguageServer class also handles dynamicData which is sent from the clients both at startup and incrementally during document changes (JavaScript references).

see [Programmatic Language Features](https://code.visualstudio.com/api/language-extensions/programmatic-language-features) for a complete understanding of language features in VS Code.

See [Language Server Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide) for my understanding of how a language server is put together.

**note :** Semantic Tokens still to be developed. See [Semantic Highlight Guide](https://code.visualstudio.com/api/language-extensions/semantic-highlight-guide) for more details.

## ucsmLanguageHandler.ts

This file contains the ucsmLanguageHandler class which implements varies methods for adding items to the completion list and hover provider for the UCS:M language.

It also provides basic symbol references using a symbolTable to store symbols and there locations in each UCS. This is used for references and definitions.

Lists of language elements like keywords, functions, objects and variables etc are loaded into the class which are used for the completion list and hover provider.

## ucsjsLanguageHandler.ts

This file contains the ucsjsLanguageHandler class which implements varies methods for adding items to the completion list and hover provider for the UCS:JS language.

Lists of language elements like functions, objects, methods and properties etc are loaded into the class which are used for the completion list and hover provider.

Library class and CVAsmManaged references are also stored and updated dynamically from the parent LanguageServer class.These are is used for references and definitions.

## ucsmValidation.ts

This file contains the ucsmValidation class which handles syntax validation (error checking) for the UCS:M language. 
Lists of language elements like functions, objects and control structures etc are loaded into the class to be used for the validation process.
The class mainly handles UCS:M syntax but also handles context aware UCS:M expression in UCS:JS.

The entry point for UCS:M validation is the validateUCSM function which iterates over the document checking each line for correct syntax.

First control structures are checked like valid For Each statements (on the first line only), then matching brackets and closed blocks like **IF ELSE END IF**.

After this comparison and assignment statements are checked. This is done by breaking the statements into individual parts which are then parsed in a Linea fashion. This is done in the EvalStatement function.

## JSON Language files

### language-configuration-ucsm.json

Language configuration file for UCS:M
See [language-configuration-guide](https://code.visualstudio.com/api/language-extensions/language-configuration-guide) for more details.

### ucsm.tmLanguage.json

Textmate grammers for UCS:M
See [Syntax Highlight Guide](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide) for more details.

### ucsm.snippets.json

Snippets file for UCS:M
See [Snippet Guide](https://code.visualstudio.com/api/language-extensions/snippet-guide) for more details.

### ucsjs.tmLanguage.json

Textmate grammers for UCS:JS
See [Syntax Highlight Guide](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide) for more details.

### ucsjs.snippets.json

Snippets file for UCS:JS
See [Snippet Guide](https://code.visualstudio.com/api/language-extensions/snippet-guide) for more details.



