**Problem:**

User clicks on the SMRT View link in SMRT Portal, and is presented with a Security Certificate Warning message, 'Wrong key usage', and the application terminates.

**Applies to:**

All supported operating systems platforms with a Java Runtime (JRE) version 6_35 through 6_40, and version 7_04 through 7_25.

**Background:**

Oracle has released numerous Java Runtime (JRE) updates, to address recently discovered security vulnerabilities. The default settings of the JRE have also changed, turning on ‘certificate revocation checking’ feature. The above listed versions of JREs have a known problem, which causes the new test to fail on the security certificates issued by Comodo Inc., such as those used by SMRT Portal and SMRT View.
Here is the full description of the [problem] (http://bugs.sun.com/bugdatabase/view_bug.do?bug_id=7174966).

**Action:**

The bug has been fixed in java7_40 (b28), but as of August 2013 the new version has not yet been made available. We recommend all users to update their JRE when the new version becomes available for their operating system. For the time being, users can change the setting for certificate revocation check, using the following [instructions] (http://www.java.com/en/download/help/revocation_options.xml).
