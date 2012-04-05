Wine project has expressed interest for having web based translation tool. To
allow them to evaluate Weblate as a choice, test server was setup for this
purpose. It is by no means official or connected to Wine and there is no plan
for merging translations back right now.

The test server can be found at:

<http://wine.weblate.org/>

Changes in Git repository are exported as:

    git://git.weblate.org/wine-master.git

Please note that due to enabled lazy commits, the repository will not
immediately get changes made in web interface.

To review changes in your existing wine checkout you can do:

    git remote add weblate git://git.weblate.org/wine-master.git
    git remote update
    git log origin/master..weblate/master
    git diff origin/master..weblate/master