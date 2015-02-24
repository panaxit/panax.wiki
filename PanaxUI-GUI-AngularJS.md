# 1. Clone Git

    git clone https://.../panaxui-angularjs.git

# 2. Install dependencies

WIP (npm, bower)

# 3. Configure (in the backend)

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
			'ng'
		],

		guis: {
		    // AngularJS
			ng: {
				root: path.join(__dirname, '..', '..', 'panaxui-angularjs', 'app', 'dist'),
				// cache // not used in angularjs (so-far)
				other: [{
					url: '/bower_components',
					path: path.join(__dirname, '..', '..', 'panaxui-angularjs', 'bower_components')
				}]
			}
		}
	};

# 4. Try AngularJS GUI webserver

Open in your browser: <http://localhost:3000/gui/ng>