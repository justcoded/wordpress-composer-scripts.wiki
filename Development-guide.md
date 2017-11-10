To easy develop scripts for WP:

1) Download wordpress-starter repo: https://github.com/justcoded/wordpress-starter
2) Create new folder like "extensions"
3) Inside packages folder create new composer.json file.

Configure this new composer.json with direct links to you packages like this:

	"repositories": {
		"wp": {
			"type": "composer",
			"url": "https://wpackagist.org"
		},
		"phpcs": {
			"type": "vcs",
			"url": "https://github.com/justcoded/phpcodesniffer.git"
		},
		"wordpress-composer-scripts": {
			"type": "path",
			"url": "extensions/wordpress-composer-scripts",
			"options": {
				"symlink": true
			}
		}
	},

4) Update your composer from project root folder:
`COMPOSER=extensions/composer.json php composer.phar update`

5) Write new scripts required to debug inside composer.json
6) You can run scripts the same as update command:
`COMPOSER=extensions/composer.json php composer.phar my-script`

7) To debug with PHPStorm/XDebug add PHP Script:
- File: composer.phar in the project root folder, 
- Arguments: my-script
- Environment variables: COMPOSER=extensions/composer.json;COMPOSER_ALLOW_XDEBUG=true

enjoy :)