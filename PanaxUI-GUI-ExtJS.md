# 1. Clone Git

    git clone https://.../panaxui-extjs.git

# 2. Configure PanaxUI `panax.js` 

(in panax-api-node)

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
				root: __dirname + '/../panaxui-gui-extjs'
			}
		}
	};

# 3. Try ExtJS GUI webserver

Open in your browser: <http://localhost:3000/gui/extjs>