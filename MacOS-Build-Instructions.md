This page describes how to build Storyboarder for the MacOS Sonoma 14.5 operating system.

# Dependencies

Storyboarder has the following build dependencies:

* Nodejs version 16.20.2

>[!Note]
>
> Use the Node Version Manager (_nvm_) tool to install multiple versions of Nodejs if necessary. See [NVM Readme](https://github.com/nvm-sh/nvm?tab=readme-ov-file#node-version-manager---) for more information.

## electron-builder Requirement

Install _electron-builder_

`````
npm install electron-builder --save-dev

`````
# Details

## Retrieve the Source

Obtain the source from Github:

`````
git clone https://github.com/WizzerWorks/wonderunit-storyboarder.git
`````

## Build Source

Use _npm_ to build the source:

`````
$ cd server && npm install && cd ..
$ npm install
$ npm start
`````