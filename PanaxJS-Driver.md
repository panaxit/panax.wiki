# 1. Clone Git Repo

    $ git clone https://github.com/panaxit/panaxjs.git
    $ cd panaxjs

# 2. Install Node.js

In case you haven't, install Node.js in the server:

> Supprted LTS versions: 
>  - Linux/OSX: >= **v0.12.*** (**64bit**)
>  - Windows 7: >= **v0.10.36** (**32bit**)

More info: https://github.com/nodejs/LTS

### Preffered method: **NVM**
> - Unix: [nvm](https://github.com/creationix/nvm)
> - Windows: [nvmw](https://github.com/hakobera/nvmw) / [nvm-windows](https://github.com/coreybutler/nvm-windows)

### **Direct download:**
>  [nodejs.org/download](http://nodejs.org/download/)

### Docker Container / Vagrant VM
> Pending

# 3. Install Modules

NPM Dependencies listed in package.json, to be installed locally:

    $ npm install

# 4. Configure `config/panax.js`

See: [Kitchensink config example](https://github.com/panaxit/panax/blob/master/wiki_resources/config)

# 5. Unit / Integration Tests

    $ npm test

# 6. ESLint (Linter)

    $ npm run eslint

# 7. Commit Changes

    $ npm run commit