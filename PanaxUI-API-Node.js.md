# Contents

1. [Clone Git](# 1. Clone Git)
2. [Install Node.js](# 2. Install Node.js)
3. [Install Modules](# 3. Install Modules)
4. [Configure `panax.js`](# 4. Configure `panax.js`)
5. [Run PanaxUI API server](# 5. Run PanaxUI API server)
6. [Test](# 6. Test)
7. [Try a GUI webserver](# 7. Try a GUI webserver)

# 1. Clone Git

**panaxui-api-node.git**

# 2. Install Node.js

Install Node.js in the server

> Latest tested versions (15.01.2015): 
> - Windows 7: **v0.10.35** (**32bit**)

### **Recommended:** Use NVM
> [nvm](https://github.com/creationix/nvm) / [nvm-windows](https://github.com/coreybutler/nvm-windows)

    nvm install latest 32
    nvm use 0.10.35 32

### **Or** directly download
>  [nodejs.org/download](http://nodejs.org/download/)

# 3. Install Modules

To be installed locally under '**panaxui-api-node**' folder

_**Recommended**_: Run `npm install` to install dependencies listed in package.json, then skip to [bullet #4](#4. Configure)

## Module dependencies listing:

### **mssql**
    npm install mssql

### **libxslt**
    npm install libxslt
> **Dependencies** (via libxmljs < node-gyp) ([source](https://github.com/TooTallNate/node-gyp#installation)):
> - Python
>     - Unix: Python v2.7
>     - Windows: [v2.7.3](http://www.python.org/download/releases/2.7.3#download)
> - C/C++ Compiler
>     - Unix: GCC
>     - Windows: [Visual Studio C++ 2010 Express](http://go.microsoft.com/?linkid=9709949)

### PENDING MODULES...

# 4. Configure `panax.js`

Adjust configuration accordingly

	/**
	 * PanaxDB
	 */
	exports.db = {

		config: {
			server: '<HOSTNAME>',
			database: '<DB_NAME>',
			user: '<USERNAME>',
			password: '<PASSWORD>'
		}

	};

	/**
	 * PanaxUI
	 */
	exports.ui = {

		config: {
			hostname: '<HOSTNAME>',
			port: <PORT_NO>,
			username: '<USERNAME>',
			password: '<PASSWORD>'
		},

		enabled_guis: [ 
			'extjs'
		],

		guis: {
			// Ext JS 5
			extjs: {
				root: __dirname + '/../panaxui-gui-extjs5'
			}
		}
	};

# 5. Run PanaxUI API server

     DEBUG=express:* node ./bin/www

or use **nodemon**:

    DEBUG=express:* nodemon -i cache ./bin/www

## Verify API

Open in your browser: <http://localhost:3000/api>

# 6. Test

## Install testing modules

To be installed globally

### **jasmine-node** (Unit Testing)
    npm install -g jasmine-node

### **frisby** (API testing)
    npm install -g frisby
> \* Note: due to a bug frisby might have to be installed locally (issue link)

## Run tests
    jasmine-node spec

# 7. Try a GUI webserver

WIP: Move to another wiki page

Open in your browser: <http://localhost:3000/gui/\<GUI_NAME\>>