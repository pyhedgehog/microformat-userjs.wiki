Sample scripts that adds [hCard](http://microformats.org/wiki/hCard)s for every LJ-user links.

1. LiveJournal already use hCard format for page owner, however logged-in user and comment authors are not wrapped as hCard's.
3. For learning purposes there are two scripts - one uses DOM API directly and should work on every browser/addons configuration.

## hcard1-livejournal.user.js

This is generic DOM version.

It works on both Greasemonkey and Scriptish.

It don't catches commenters in LJ-styles where comments loaded as &lt;iframe&gt;.

## hcard2-livejournal.user.js

This version uses jQuery loaded by LJ page.

It doesn't works in Scriptish.
