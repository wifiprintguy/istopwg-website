# PWG Web Site

This repository contains the [PWG web site](https://www.pwg.org) code, core web
pages, and resource files.


## Directory/File Organization

The web site repository is generally organized by workgroup or topic:

- `3d`: 3D Printing information
- `blog`: Blog articles, usually announcements or summaries of meetings.
- `chair`: PWG officers page and other general PWG information.
- `cloud`: Information about the (inactive) Cloud Imaging Model workgroup.
- `dynamo`: The PHP site code - mainly a templating engine with some management
  functions thrown in.
- `ids`: Information about the Imaging Device Security workgroup.
- `ipp`: Information about the Internet Printing Protocol workgroup.
- `pwg-logos`: Logo images for member companies.
- `sm`: Information about the (inactive) Semantic Model workgroup.
- `wims`: Information about the (inactive) Workgroup for Imaging Management
  Services.

The `index.html` and `standards.html` files are placeholders for the
corresponding PHP files in the `dynamo` directory.  All other HTML files get
the standard site template applied to them, while other files are passed to the
web browser as-is.

Changes pushed to the `dynamo` directory are updated on the web site.  Changes
to other directories will not appear on the PWG web site since they are
currently hosted by the FTP server from the
[`pub/pwg/www`](https://ftp.pwg.org/pub/pwg/www) directory.


## Architecture

The web site uses Apache, PHP, and a SQL database (currently MariaDB).
Configuration files that can be used for testing can be found in the
`dynamo/config` directory.

The `site.cfg.tmpl` file is the template for the site configuration.  Copy this
file to `site.cfg` and edit as needed for your local setup.

An Apache 2.4.x configuration template is called `pwg-apache.conf`.  You'll need
`mod_actions`, `mod_php`, and `mod_ssl` enabled on your server.

PHP support requires a larger upload limit than the default `php.ini` file
allows, as listed in the `pwg-php.ini` file.

The SQL table definitions and sample data are in `pwg.sql`, `selfcert.sql`, and
`test.sql`.  The `loadtest.sh` script can be used to setup the proper database
for testing.


## PHP Versions

The `dynamo` code is meant to run on PHP 5.4 through PHP 8.5.  It has been
tested on PHP 8.5 and checked for PHP 5.4 with PHPCompatibility (see below).
Production currently runs PHP 5.4, and changes pushed to `dynamo` go live there right away, so every
change must still work on PHP 5.4.  Don't use the `??` operator, type
declarations or other PHP 7 and later syntax until production is upgraded.

To check a change, run the
[PHPCompatibility](https://github.com/PHPCompatibility/PHPCompatibility)
standard for PHP_CodeSniffer.  Use version 10.x (9.x predates PHP 8), and check
both ends of the range:

    phpcs --standard=PHPCompatibility --runtime-set testVersion 5.4- dynamo/
    phpcs --standard=PHPCompatibility --runtime-set testVersion 7.4- dynamo/

The second run matters: with a range that starts at PHP 8, some problems, such
as PHP 4-style constructors, are not reported.  Both runs currently report
only notes about the `htmlspecialchars()` default flags, which changed in
PHP 8.1 and are safe here.


## 2026 Maintenance Updates

These changes keep the existing site working on current PHP versions.  The
site's structure and appearance are unchanged.

PHP 8 compatibility:

- PHP 4-style constructors (a method named after its class) are renamed to
  `__construct()`.  PHP 8 no longer calls them, so objects were never loaded
  from the database and pages showed empty data.
- `each()`, removed in PHP 8, is replaced with `foreach` in the bulk-edit
  handlers.
- `"${var}"` string interpolation (deprecated) is changed to `"{$var}"`.
- Short open tags (`<?`, `<?print`) are replaced with `<?php` and `<?=`, so
  `short_open_tag` can be off.
- The database connection sets PDO's error mode to silent explicitly.  PHP 8
  changed the default to throwing exceptions, and the code checks return
  values instead.
- The login check compares `$LOGIN_ID` with `0` instead of `""`, which PHP 8
  compares differently.
- The page options (`?U5`, `?L+I0` and so on) are read from the query string
  when PHP doesn't provide `$argv`, so the site no longer needs
  `register_argc_argv` to be on.
- Array values in request input (for example `name[]=x`) are replaced with
  `""`.  On PHP 8 they caused a fatal error that showed a server file path.

Bug fixes:

- Saving an organization failed silently, because its dates were stored as
  integers and rejected by the database.
- Bulk updates are now all-or-nothing.  They used `BEGIN TRANSACTION`, which
  MySQL doesn't accept, so each row was saved separately.  Now a failed save
  rolls back the whole batch and shows an error.  Saves that don't change
  anything are no longer counted as failures.
- The message for an invalid email address (`$EMAIL_REQUIREMENTS`) was never
  defined, so it showed as blank.

Dead links and resources:

- The Privacy Policy links (About menu, page footer, cookie notice) point at
  `https://isto.org/privacy-policy/`.  The old `ieee-isto.org` domain no longer
  exists.
- Pages no longer load Google's retired `jsapi` loader or the old Custom
  Search stylesheet (which returned 404).  The unused `pwg-search.js`, written
  for Google's retired AJAX Search API, is removed.
- The home page links to `/3d/` instead of `/3d`, avoiding a redirect.
- `wrap.php` recognizes `.jpg` and `.jpeg` files (the pattern was mistyped),
  and the site no longer sends the obsolete `X-UA-Compatible: IE=9` header.

Configuration:

- `dynamo/config/.htaccess` uses Apache 2.4 syntax (`Require all denied`)
  instead of `Deny from all`.  `pwg-apache.conf` now allows `AuthConfig`
  overrides so it returns 403 instead of 500.
- `pwg-apache.conf` returns 404 for `.git` and Markdown files.
- `pwg-php.ini` no longer sets `short_open_tag`.


## Local Test System Notes

These notes come from setting up a test system on Ubuntu 26.04 (PHP 8.5,
Apache 2.4, MariaDB 11.8):

- Ubuntu home folders are private, so run `chmod o+x` on your home folder and
  the checkout so Apache can read the site.
- The repository has no top-level `index.html` (production has a placeholder),
  so add `DirectoryIndex index.html /dynamo/index.php` to the virtual host.
- Ubuntu runs Apache with `MemoryDenyWriteExecute=yes`, which makes PHP log a
  "PCRE JIT" warning on every page.  Add `pcre.jit = 0` to your PHP settings.
- Restart Apache, not just reload it, after changing PHP settings.
- `loadtest.sh` ends with a harmless error about the "submission directory",
  left over from the retired self-certification system.
- The test accounts in `test.sql` have an unknown password.  To set one,
  generate a hash with `openssl passwd -6` and update that user's `hash`
  column in the local database.
- Document uploads go by FTP to the real `ftp.pwg.org` archive, so don't
  attach files when testing.  Install a local mail catcher (such as Mailpit)
  before testing the pages that send email.
