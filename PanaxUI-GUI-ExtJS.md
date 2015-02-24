# 1. Clone Git

    git clone https://.../panaxui-extjs.git

# 2. Configure (in the backend)

#### `panaxui-api-node/config/panax.js` 

	/**
	 * PanaxUI
	 */
	exports.ui = {

		hostname: 'localhost',
		port: 3000,
		username: '<USERNAME>',
		password: '<PASSWORD>',

		enabled_guis: [ 
			'extjs'
		],

		guis: {
			// Ext JS 5
			extjs: {
				root: path.join(__dirname, '..', '..', 'panaxui-extjs'),
				cache: path.join(__dirname, '..', '..', 'panaxui-extjs', 'cache', 'app'),
				other: []
			}
		}
	};

# 3. Try ExtJS GUI webserver

Open in your browser: <http://localhost:3000/gui/extjs>