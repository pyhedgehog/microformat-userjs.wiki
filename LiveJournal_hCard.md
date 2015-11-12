Sample scripts that adds [hCard](http://microformats.org/wiki/hCard) and [h-card](http://microformats.org/wiki/h-card) microformats for every LJ-user links.

1. LiveJournal already use hCard format for page owner, however logged-in user and comment authors are not wrapped as hCard's.
1. For learning purposes there are two scripts - one uses DOM API directly and should work on every browser/addons configuration.

## hcard1-livejournal.user.js

[hcard1-livejournal.user.js source](https://github.com/pyhedgehog/microformat-userjs/blob/master/userjs/hcard1-livejournal.user.js)  
[Install](https://raw.githubusercontent.com/pyhedgehog/microformat-userjs/master/userjs/hcard1-livejournal.user.js)

This is generic DOM version.

It works on both Greasemonkey and Scriptish.

It don't catches commenters in LJ-styles where comments loaded as &lt;iframe&gt;.

## hcard2-livejournal.user.js

[hcard2-livejournal.user.js source](https://github.com/pyhedgehog/microformat-userjs/blob/master/userjs/hcard2-livejournal.user.js)  
[Install](https://raw.githubusercontent.com/pyhedgehog/microformat-userjs/master/userjs/hcard2-livejournal.user.js)

This version uses jQuery loaded by LJ page.

Currently this script is not compatible with all browsers/addons:
* Firefox+Greasemonkey - ![](https://upload.wikimedia.org/wikipedia/en/thumb/f/fb/Yes_check.svg/20px-Yes_check.svg.png)good
* Firefox+Stylish - ![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a2/X_mark.svg/20px-X_mark.svg.png)dead
* Chrome - ![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Yellow_check.svg/20px-Yellow_check.svg.png)unknown
* Chrome+Tampermonkey? - ![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Yellow_check.svg/20px-Yellow_check.svg.png)unknown
* Chromium - ![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Yellow_check.svg/20px-Yellow_check.svg.png)unknown
* Opera - ![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Yellow_check.svg/20px-Yellow_check.svg.png)unknown
