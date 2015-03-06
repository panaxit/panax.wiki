# 1. Clone Git

    git clone https://.../panaxui-nodejs.git

# 2. Install Node.js

Install Node.js in the server (in case you haven't):

> Tested versions: 
> - (15.01.2015)
>     - Windows 7: **v0.10.35** (**32bit**)
> - (30.01.2015)
>     - Windows 7: **v0.10.36** (**32bit**)

### **NVM:**
> - Unix: [nvm](https://github.com/creationix/nvm)
> - Windows: [nvmw](https://github.com/hakobera/nvmw) / [nvm-windows](https://github.com/coreybutler/nvm-windows)

### **Direct download:**
>  [nodejs.org/download](http://nodejs.org/download/)

### Docker Container
> Pending

### Vagrant VM
> Pending

# 3. Install Modules

Dependencies listed in package.json, to be installed locally:

    npm install

### **libxslt** extra dependencies:

libxslt depends on libxmljs, a library with native LibXML bindings, which in turn depends on node-gyp for binary compilation ([more info](https://github.com/TooTallNate/node-gyp#installation)), therefore the following software is needed:

> - Python
>     - Unix: Python v2.7
>     - Windows: [v2.7.3](http://www.python.org/download/releases/2.7.3#download)
> - C/C++ Compiler
>     - Unix: GCC
>     - Windows: [Visual Studio C++ 2010 Express](http://go.microsoft.com/?linkid=9709949)

# 4. Configure `config/panax.js`

	/**
	 * PanaxDB
	 */
	exports.db = {
		server: '<HOSTNAME>',
		database: '<DB_NAME>',
		user: '<USERNAME>',
		password: '<PASSWORD>'
	};

# 5. Run PanaxUI API server

     DEBUG=express:* node ./bin/www

or use **nodemon**:

    DEBUG=express:* nodemon -i cache ./bin/www

or use **forever**:

    forever start ./bin/www

## Verify API

Open in your browser: <http://localhost:3000/api>