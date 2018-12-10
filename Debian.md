Server used for Debian Handbook (http://debian-handbook.info/) translation
as some of the translators expressed interest in using it.

The server can be found at:

<http://debian.weblate.org/>

Changes in Git repository are exported as:

    git://git.weblate.org/debian-handbook.git

Please note that due to enabled lazy commits, the repository will not
immediately get changes made in web interface.

To review changes in your existing wine checkout you can do:

    git remote add weblate git://git.weblate.org/debian-handbook.git
    git remote update
    git log origin/master..weblate/master
    git diff origin/master..weblate/master

# Information about setup

This is pretty much standard Weblate installation, lazy commits and offloaded indexing are enabled.

# PoC by [letstryharder](https://hackerone.com/letstryharder)

Malicious user can add Arbitrary instructions to the wiki page which is lacking the write permissions, which might eventually lead to misleading user to executing malciious commands on his system. For example downloading malicious scripts ( since attacker can potentially change those repository links provided in above instructions) and executing them.