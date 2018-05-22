Packages you will need installed (on a Debian/Ubuntu system - there are probably similar names for other platforms) are:

* default-jre
* ant
* openjdk-6-jdk

Branch the git repository and change into the directory containing the source. to build a version you can run install the packages listed above then run 'ant'.

Note for the release developers - the steps to create a new release are essentially:
1. edit the src/com/carolinarollergirls/scoreboard/version/release.properties file, to update the release version to the correct new number, then commit the change, and git push
1. create a git tag, e.g. "git tag v0.3.0-beta4", then push the tag - note you have to specify "git push --tags" because tags are not pushed by default
1. clean up your tree - i.e. remove any backup files or other files that you've added that shouldn't be in an official build; sometimes I just do a clean git clone into a new directory, so i'm sure there isn't any extra stuff around - since we have multiple devels now, if you do a fresh clone, might be a good idea to verify nobody else checked in anything since you created the new release tag (e.g. check "git diff v0.3.0-beta4" shouldn't show any diff if you just created that tag).
1. run "ant release", which will create a file e.g. "release/crg-scoreboard_0.3.0-beta4.zip", which you can then upload into sf.net.
