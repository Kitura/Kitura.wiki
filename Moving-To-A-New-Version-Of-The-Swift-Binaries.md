WORK IN PROGRESS - IGNORE FOR NOW

When a new version of the [Swift binaries](https://swift.org/download/) comes out, we should follow the following steps:

1) Install the latest binaries (SWIFT) on OS X and Linux (Ubuntu v15.10) (SWIFT AND LIBSIDPATH).
2) Test the develop branch to determine if it builds just fine on both operating systems. COMPILATION OF KITURRA AND TEST CASES.
IF EVERYTHING BUILDS FINE, THEN NOTIFIT CI PERSON SO THAT DOCKER IMAGE IS UPDATES.
3) If the develop branch does not compile (KITURA AND TEST CASES), then create a separate branch from develop to make any necessary changes to build Kitura modules/packages.
4) Make sure that Kitura builds. Make sure the test cases build too.
5)