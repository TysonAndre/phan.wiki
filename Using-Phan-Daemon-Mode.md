Introduction
============

Description
-----------

Daemon mode was first introduced in https://github.com/etsy/phan/pull/563

The client (`./phan_client -l path/to/file.php`) can be used from your editor or IDE to detect all of Phan's issue types on a single file (undefined methods, variables) with extremely low latency.
This is useful on codebases with hundreds or thousands of PHP files.

There are two components:

1. A daemon server (`./phan --daemonize-tcp-port 4846 --quick`), where the main process pauses at the parse phase. It accepts requests, and re-parses files to get the new class/method/function/constant/property definitions when the code base changes.
2. A client (`./phan_client`), which simply queries the server for what Phan's analysis would be for a single file.

Requirements
------------

The latest etsy/phan dev-master, or the 0.9.2 release or newer.
To run the Phan server, you must have the pcntl extension installed (Requires Mac/Linux OS, and for that extension to be installed and enabled in PHP).
It may also be possible for Windows users to run the phan server with docker using a volume (TODO: https://docs.docker.com/docker-for-windows/)

Editor Integration
==================

Editor integration currently requires you to manually start the phan server for the project you are working on. To start phan with the default port and with low latency, execute the following command.
`./phan --daemonize-tcp-port 4846 --quick`


Currently, there are examples for the following editors:

1. Vim: Run phan_client on save in Vim, show the results: https://github.com/etsy/phan/blob/master/plugins/vim/phansnippet.vim
2. Emacs: Run phan_client while the file is being edited in Emacs. Depends on flycheck (Alternately, it can be configured to run only when saving a files): https://github.com/TysonAndre/flycheck-phanclient

Long term, https://github.com/Microsoft/language-server-protocol may be supported alongside this or instead of this, starting with issue detection.

### Checking that the server works

```bash
# 1. Edit a file to include a call to an undefined function, etc. as a sanity check
# Invoke phan (`./phan_client` or `php ./phan_client`)
./phan_client --verbose path/to/file/in_project.php
# 2. You should see it emit errors, in a format similar to the format `php -l` uses
# 3. Undo changes to the file, run phan again
./phan_client --verbose path/to/file/in_project.php
# 4. The errors should have disappeared.
# 5. Try out one of the editor plugins
```