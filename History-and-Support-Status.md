Wonder Unit is no longer maintaining the original source code.

According to **audionerd**:

Officially, Storyboarder for desktop is no longer being maintained by Wonder Unit, Inc. Charles started a new company and is building a web app that incorporates the features of Storyboarder: https://storyboarder.com/.

From their FAQ:

We are no longer developing the old Storyboarder. We're putting all our effort into the latest evolution.

My assumption is that there will never be another official binary release of Storyboarder for desktop from Wonder Unit, Inc.

Storyboarder 3.1 was almost done, with a totally rewritten Print and PDF Export feature, native Apple silicon support, and a few other fixes, including a fix for video export. But we never finished testing it with users, so it wasn’t considered stable enough to release. That’s the version in the master branch here currently.

I have a fork with a few additional fixes for Storyboarder 3.1 at https://github.com/audionerd/storyboarder, and in my brief testing I found it to be stable (and much faster on Apple silicon), but I wouldn't trust it with any production files. So if you’re going to try it, be sure to make backups first!

You can find build instructions in DEVELOPERS.md, but in short:

To run the app:

`````
git clone git@github.com:audionerd/storyboarder.git
cd storyboarder
asdf install
npm install -g electron-builder@22.14.13
npm install
cd server && npm install && cd ..
npm start
`````

To build a Storyboarder.app binary for Apple silicon:

`````
npm run build
CSC_IDENTITY_AUTO_DISCOVERY=false electron-builder build -m --arm64 --dir
open dist/mac-arm64/Storyboarder.app
`````

# Licensing

Licensing for the Wonder Unit software is very confusing.

Here are the thoughts from the original creator on what the OSS license model should be: [Charles Forman discussion on Wonder Unit web site](https://wonderunit.com/thoughts-on-free-and-open-source/). So based on this document, let's assume that the software is available under the MIT licensing model. WizzerWorks contributions will also be made through the MIT license.