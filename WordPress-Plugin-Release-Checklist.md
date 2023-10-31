## WordPress Plugin Release Checklist

This is the short checklist to update this plugin. Before every release you need to change the necessary information.
- [ ] Updated `Stable Tag` in `readme.txt`
- [ ] Updated `version` in `package.json`
- [ ] Updated `Version` in `thrivedesk.php`
- [ ] Updated `Tested up to` in `thrivedesk.php`and `readme.txt`
- [ ] Update the changelog
- [ ] Created tags/release in github

***

Now, Lets explain all the options and information. This may help you to understand the process better.

### Version Number 
**Use proper version number.**
Consider a version format of X.Y.Z (Major.Minor.Patch). More details [SemVer](https://semver.org/#semantic-versioning-specification-semver)

### Step 1: Update version info in plugin header

Update the `Version Number` or `Stable Tag` info in the following files:

* `readme.txt`
* `package.json`
* `thrivedesk.php`

Update `Tested up to` in `readme.txt` and `thrivedesk.php` file to the latest minor WordPress release (Use 2 digits only unless necessary). ex: `6.2`

Also update version number in php code in `thrivedesk.php` file. find something like `public $version = '1.1.1';`

These plugin headers details guidelines can be found here [Header Requirements](https://developer.wordpress.org/plugins/plugin-basics/header-requirements/)

> Since WordPress 5.8 plugin readme files are not parsed for requirements. This means that headers Requires PHP and Requires at least are going to be parsed from plugin’s main PHP file. 
> `thrivedesk.php` is the plugin main file

### Step 2: Update the changelog

Update the plugin changelog to reflect the changes in the new release in your `readme.txt` file.
Find the `== Changelog ==` block and just after this line.

here is the format:
```
== Changelog ==

= 3.1.5 =
*Release Date - 13 October 2015*

* Closes a potential XSS vulnerability.

= 3.1.4 =
*Release Date - 24 September 2015*

* Fixed a bug that could cause comments caught as spam to be placed in the Pending queue.
* Link previews are enabled for all links inside comments, not just the author's website link.
```

Example of official release [akismet](https://github.com/wp-plugins/akismet/blob/master/readme.txt)

### Step 2: Release tag

Create a new draft release on the [releases](https://github.com/thrivedesk/wp-thrivedesk/releases) page and give it a version number. Add any necessary changelogs and publish the release.


### Step 4: Announce the release

Announce the release of the new plugin version on social media and in the plugin forums.

## Additional notes

* Make sure to complete step 1 and step 2 before releasing the plugin.
* The system will automatically deploy the plugin to WordPress.org.


## WP.ORG release pipeline

We are using gihub action to upload our plugin to WP plugin directory. Its triggers or update for all the tags created. So when you create a tag, it will update that code to the WP directory. Please follow this guide for details [10UP Action Wordpress Plugin Deploy](10up/action-wordpress-plugin-deploy@stable)
