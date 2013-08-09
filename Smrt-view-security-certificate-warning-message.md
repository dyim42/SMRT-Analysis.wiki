Both portal and view use a Comodo certificate that currently has [this bug](http://bugs.sun.com/bugdatabase/view_bug.do?bug_id=7174966).

The bug has been fixed in java7_40 (b28), but the new version has not yet been officially released, it’s only available in the [openjdk preview]( http://jdk7.java.net/download.html).

To work around this problem, change the Java’s settings for certificate revocation check, using [instructions from Java](http://www.java.com/en/download/help/revocation_options.xml).
