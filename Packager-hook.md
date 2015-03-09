If neither `--pecl` nor `--git` are explicitely given, `pharext` looks for a `pharext_install.php` in `--source`. 

This script will be exectuted by the Packager. It must return a callable with the following signature:

	function(pharext\Packager $pkg, $path) : function(pharext\Packager $pkg, $path);

So, the callback should return another callable. The primary callback is meant to set things like `--name` and `--release`, so you don't have to on the command line; build automation FTW.

The secondary callback is meant to create the file iterator of the source dir, but if you're in a git clone, you might easily just return a new `pharext\SourceDir\Git` and be done.

### Example for pecl_http
	<?php

	namespace pharext;

	return function(Packager $packager, $path) {
		$args = $packager->getArgs();
		$args->name = "pecl_http";
		$args->release = current(preg_filter("/^.*PHP_PECL_HTTP_VERSION\s+\"(.*)\".*$/s", "\$1", file("php_http.h")));
		return function (Packager $packager, $path) {
			return new SourceDir\Git($packager, $path);
		};
	};

## Installer hook

Please see the "[Instraller hook](https://github.com/m6w6/pharext/wiki/Packager-hook)" document to learn how to add your own command line arguments to the extension PHAR.