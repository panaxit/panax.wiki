# Description

> **PanaxCLI** is a Node command-line application that provides an interface to run PanaxDB commands using the abstract class module Panax.js

# Usage

	$ ./panax-cli -h

	  Usage: panax-cli [options] [command]


	  Commands:

		config      Manage Panax configurations
		cache       Manage Panax cache
		metadata    Manage Panax metadata
		file        Run PanaxCLI commands from batch file
		help [cmd]  display help for [cmd]

	  PanaxCLI is a Node command-line application that provides an interface to run PanaxDB commands using the abstract class module Panax.js

	  Options:

		-h, --help     output usage information
		-V, --version  output the version number

## Config

	$ ./panax-cli config -h

	  Usage: panax-cli-config [options] [command]


	  Commands:

		add         Add configuration
		remove      Remove configuration
		list        List configuration(s)
		help [cmd]  display help for [cmd]

### Config Add

	$ ./panax-cli config add -h

	  Usage: panax-cli-config-add <catalogPath> <columnPath> <propertyPath|command> <value>

### Config Remove

	$ ./panax-cli config remove -h

	  Usage: panax-cli-config-remove <catalogPath> <columnPath> <propertyPath|command>

### Config List

	$ ./panax-cli config list -h

	  Usage: panax-cli-config-list [catalogPath [columnPath]]
## Cache

	$ ./panax-cli cache -h

	  Usage: panax-cli-cache [options] [command]


	  Commands:

		clear       Clear cache
		help [cmd]  display help for [cmd]

## Metadata

	$ ./panax-cli metadata -h

	  Usage: panax-cli-metadata [options] [command]


	  Commands:

		rebuild     Rebuild metadata
		help [cmd]  display help for [cmd]

## File

	$ ./panax-cli file -h

	  Usage: panax-cli-file <file.px>

# Example

File **test.px**:

	config list dbo.Logs
	config add dbo.Logs Nombre @whatever 'I am a test'
	config list dbo.Logs
	config remove dbo.Logs Nombre @whatever
	config list dbo.Logs
	cache clear
	metadata rebuild

**Run**:

	$ ./panax-cli file test.px
	Running Panax commands from `test.px`: