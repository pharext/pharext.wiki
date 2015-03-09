The packager will look for a `pharext_install.php` file within the root of the source dir. 

This script will be executed by the Installer; it must return a callable with the following signature:

	function(pharext\Installer $installer) : function(pharext\Installer $installer);

So, again, the callback should return another callable.

The primary callback is meant to add your own command line arguments to the CliArgs parser, and the secondary callback is meant to process those arguments.

### Example for pecl_http

	<?php

	namespace pharext;

	use pharext\Cli\Args as CliArgs;

	return function(Installer $installer) {
		$installer->getArgs()->compile([
			[null, "with-http-zlib-dir", "Where to find zlib",
				CliArgs::OPTARG],
			[null, "with-http-libcurl-dir", "Where to find libcurl",
				CliArgs::OPTARG],
			[null, "with-http-libevent-dir", "Where to find libev{,ent{,2}}",
				CliArgs::OPTARG],
			[null, "with-http-libidn-dir", "Where to find libidn",
				CliArgs::OPTARG],
		]);

		return function(Installer $installer) {
			$opts = [
				"with-http-zlib-dir",
				"with-http-libcurl-dir",
				"with-http-libevent-dir",
				"with-http-libidn-dir",
			];
			$args = $installer->getArgs();
			foreach ($opts as $opt) {
				if (isset($args[$opt])) {
					$args->configure = "--$opt=".$args[$opt];
				}
			}
		};
	};

#### PECL source dirs
For `--pecl` source dirs a `pharext_install.php` script is automatically generated from the `package.xml` which determines the extension's name and release version, adds defined configure options and automatically generates a file list.
