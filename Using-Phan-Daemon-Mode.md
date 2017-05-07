Introduction
============

Description
-----------

Daemon mode was first introduced to Phan in https://github.com/etsy/phan/pull/563

The client (`./phan_client -l path/to/file.php`) can be used from your editor or IDE to detect Phan issues on a single file (undefined methods, variables) **with low latency** (< 0.1 seconds).
This is useful on large codebases with hundreds or thousands of PHP files, where the full analysis may take minutes to run.

There are two components:

1. A daemon server (`./phan --daemonize-tcp-port 4846 --quick`) which responds to requests. The basic idea is that it pauses at the parse phase, and then runs the analysis phase on only a single file (or small list of files).

   It accepts requests over TCP, re-parses files to get the new class/method/function/constant/property definitions when the code base changes, and then forks a new process which will analyze the requested file(s) and send the response.
2. A client (`./phan_client`), which simply queries the server (over TCP) to quickly get Phan's analysis result for a single file.

Configuration
-------------

The same .phan/config.php works for the daemon mode.

It's recommended to pass `--quick` when starting the daemon. Analysis would take longer if Phan also analyzes the functions/methods that are called by the file(s) being analyzed.

Requirements
------------

The latest etsy/phan dev-master, or the 0.9.2 release or newer.

To run the Phan server, you must have the pcntl extension installed (Requires Mac/Linux OS, and for that extension to be installed and enabled in PHP).

It may also be possible for Windows users to run the phan server with docker using a volume (TODO: https://docs.docker.com/docker-for-windows/)

Using phan_client from an editor
================================

Editor integration requires you to manually start the Phan server for the project you are working on.

To start Phan with the port clients use by default (and with low latency), execute the following command from the root of the directory being analyzed:

```bash
# e.g. vendor/bin/phan if it's installed as a project dependency.
# Note: you may want to install Phan into a separate directory from the PHP projects you will be working on,
# to avoid accidentally modifying or deleting files while it is running.
path/to/phan --daemonize-tcp-port 4846 --quick
```


Currently, there are clients of Daemon mode for the following editors:

1. Vim: Run phan_client on save in Vim, show the results: https://github.com/etsy/phan/blob/master/plugins/vim/phansnippet.vim
2. Emacs: Run phan_client while the file is being edited in Emacs. (Alternately, it can be configured to run only when saving a file):

   This depends on flycheck being installed.

   See https://github.com/TysonAndre/flycheck-phanclient
3. Other: Try to adapt an existing plugin or configuration which uses php's syntax checks (`--syntax-check`/`-l`) (`php -l [-f] path/to/file.php`) to use `phan_client` (`path/to/phan_client -l path/to/file.php`).
   (The error message format from `./phan_client` is almost the same, and `phan_client` run and outputs PHP's syntax check before running Phan checks.)

Long term, https://github.com/Microsoft/language-server-protocol seems to make more sense to support, starting with issue detection.

### Checking that the server works

```bash
# 1. Edit a file to include a call to an undefined function, etc. as a sanity check
# Invoke phan (`./phan_client` or `php ./phan_client`) with a relative or absolute path to the file being analyzed.
# NOTE: This must be a file which is in the phan config's list of files/directories to analyze
./phan_client --verbose path/to/file/in_project.php
# 2. You should see it emit errors, in a format similar to the format `php -l` uses
# 3. Undo changes to the file, run phan again
./phan_client --verbose path/to/file/in_project.php
# 4. The errors should have disappeared.
# 5. Try out one of the editor plugins
```

### Known bugs and limitations

Occasionally, daemon mode will lose track of definitions for classes/methods, e.g. when switching between git checkouts.
In that case, stop the phan server and start it again.

The Phan config won't be reloaded if it changes.

### FAQ

**Why use pcntl and forked processes for the daemon?**:
Phan is under development, and the data representation it uses is frequently modified.
There is some caching done by the analysis mode, which would be hard to undo, and take a lot of time).
This approach has the best chance of working, without interfering with (or being accidentally broken by) the development of Phan's analysis implementation.

This is similar to the reason why the sqlite3 database is no longer included.