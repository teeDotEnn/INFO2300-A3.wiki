This repo is integrated with DigitalOcean's app service for CI.

DigitalOcean is monitoring the repository for changes, and automatically builds and deploys changes to a container that they host and make accessible.

There were a few things that I ran into as I was working on this that are likely pitfalls that anyone else trying to build an app with just the Node.js standard library may fall into, if they are also trying to integrate with DigitalOcean.

1. Your main file must be called index.js or server.js. Maybe I'm just not used to using Node.js, but this caught me off guard. If your main entry point for the app is not named index.js or server.js, the build process on the DigitalOcean servers will fail. 

2. You must run `npm install` at least once, or you will be missing package-lock.json. If this file is missing, the build will fail.