# Welcome to the wp-thrivedesk wiki!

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