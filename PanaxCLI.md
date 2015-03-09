# Description

> **PanaxCLI** is a Node command-line application that provides a interface to run **PanaxDB commands** using the abstract class PanaxDB.js

# Usage

## Options

    # ./panax-cli
    
    Usage:

    panax-cli COMMAND [--db DBNAME] [command-specific-options]

    Commands:

    config
    cache
    metadata

## Config

    # ./panax-cli config

    Options:

    list [<catalogPath> [<columnPath> [<propertyPath|command>]]]

    add <catalogPath> <columnPath> <propertyPath|command> value

    remove <catalogPath> [<columnPath>] <propertyPath|command>

## Cache

    # ./panax-cli cache

    Options:

    clear [<catalogPath>]

## Metadata

    # ./panax-cli metadata

    Options:

    rebuild
