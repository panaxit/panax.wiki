# 1. Clone Git

...

# 2. Install Node.js

Install Node.js in the server

> Latest tested versions (15.01.2015): 
> - Windows 7: **v0.10.35** (**32bit**)

### **Recommended:** Use NVM
> [nvm](https://github.com/creationix/nvm) / [nvm-windows](https://github.com/coreybutler/nvm-windows)

    nvm install latest 32
    nvm use 0.10.35 32

### **Or** direct download
>  [nodejs.org/download](http://nodejs.org/download/)

# 3. Install Modules

To be installed under '**panaxui/node/**' folder

_**Optional**_: Run `npm install` to install dependencies listed in package.json, then skip to [bullet #3](#3. Run tests)

### **mssql**
    npm install mssql

### **libxslt**
    npm install libxslt
> **Dependencies** (via libxmljs < node-gyp) ([source](https://github.com/TooTallNate/node-gyp#installation)):
> - Python v2.7
>     - Windows: [v2.7.3](http://www.python.org/download/releases/2.7.3#download)
> - GCC
>     - Windows: [Visual Studio C++ 2010 Express](http://go.microsoft.com/?linkid=9709949)

# 4. Configure

Ajust configuration accordingly

### panaxdb.js
	exports.config = {
		server: 'localhost',
		database: 'demoapp',
		user: 'sysadmin',
		password: '1234'
	};

### panaxui.js
	exports.config = {
		host: 'localhost',
		port: 3000,
		username: 'webmaster',
		password: '1234'
	};

# 5. Run PanaxUI API server

     set DEBUG=panaxui-api-node && node bin/www
or

    set DEBUG=panaxui-api-node && nodemon bin/www

## Verify API description

Open in your browser: <http://localhost:3000/api>

# 6. Test

## Install testing modules

### **jasmine-node**
    npm install -g jasmine-node

### **frisby** (API testing)
    npm install -g frisby

## Run tests
    jasmine-node spec

# 7. WIP......