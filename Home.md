Welcome to the cvucsedit wiki!

This wiki is targeted at developers that wish to contribute to the development of this extension.
If you are trying to find information about how to use this extension, please refer to the [readme](https://github.com/SageBilt/cvucsedit/blob/main/README.md) file.

## Configuring VS Code for development

1. Make sure [node.js](https://nodejs.org/en) is installed.
2. Pull master branch from repo
3. create a new branch from master
4. Install dependencies by running the below commands.
- npm install mssql
- npm install vscode-languageserver
- npm install vscode-languageclient
- npm install @babel/parser
- npm install @babel/traverse

## understanding the code structure

See the [structure](https://github.com/SageBilt/cvucsedit/wiki/structure) page to get a fuller understanding of how the extension is put together.

## Pushing commits
In order to push commits back to the repo you will need to be added as a collaborator to have write access.

The master branch is protected so commits cannot be pushed directly. Instead you should be making commits on a separate branch, pushing back to the repo and creating pull requests to have your changes merged into the master branch.

For more details on pull requests, see [here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests). 
