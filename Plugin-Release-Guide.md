This is the step by step guide to release ThriveDesk WordPress plugin.

We follow [Semantic versioning](https://semver.org/) for our product with a little twist.

> As this is not a very big plugin that receive regular update we follow the `Two Digit` most of the time for release. We only use `third` digit for immediate patch that cause by the `second` digit. If `1.1` release break something that need immediate patch then release `1.1.1`.

## Step 1: Update version number of following files
1. [readme.txt](https://github.com/thrivedesk/wp-thrivedesk/blob/develop/readme.txt) file
```
Stable Tag: 1.1.1
```
2. [thrivedesk.php](https://github.com/thrivedesk/wp-thrivedesk/blob/develop/thrivedesk.php)
```
 * Version:             1.1.0
```
and
```
public $version = '1.1.1';
```
## Step 2: Add changelog to readme file
There's a **changelog** section bottom of the `readme.txt` file. Add version number and write proper and descriptive changelog there. Make sure its human readable and easy to understandable. 

❌ Don't
```
Fix: Revert pro plan
Update: Routing update
```
✅ Do
```
Fix: Accidentally removed pro plan support for WPPortal and adding it again.
Update: Updated routing class to avoid conflict with WooCommerce/EDD
```
## Step 3: Release

Push all your changes and and create a tag. Once you push the tag Github will automatically deploy the plugin to Wp.org.

👉🏼 **IMPORTANT:** Tag name should match with the `version` number.

We are using [10 action](https://github.com/10up/action-wordpress-plugin-deploy) to automate the release process and deploy to WP.og repo. In case of confusion, please check their github repo.



---

To release a version you need to do the following:
### step 1: Update version info to the following files 
change the `Stable Tag` `Requires PHP` `Tested up to` : WordPress version and `Requires at least` : PHP version.
1. [readme.txt](https://github.com/thrivedesk/wp-thrivedesk/blob/develop/readme.txt)
```
Requires at least: 4.9
Tested up to: 6.3.1
Stable Tag: 1.1.1
Requires PHP: 5.5
```
2. [package.json](https://github.com/thrivedesk/wp-thrivedesk/blob/develop/package.json)
```
"version": "1.0.18",
```
3. [thrivedesk.php](https://github.com/thrivedesk/wp-thrivedesk/blob/develop/thrivedesk.php)
```
 * Requires PHP:        5.5
 * Requires at least:   4.9
 * Tested up to:        6.3.1
 * Version:             1.1.0
```
In the PHP code
```
public $version = '1.1.1';
```

### Step 2: Release Tag with version number 
Go to [releases](https://github.com/thrivedesk/wp-thrivedesk/releases) and Create a new draft and publish. 
* Give necessary release changelogs.
* Please give PR for your changes, after a review is done merge it and change the necessary information. 

Before you release make sure to complete step 1 and step 2. System will auto deploy to wordpress.org.