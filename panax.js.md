# `panax.js` main config file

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