WORK IN PROGRESS - IGNORE FOR NOW

When a new version of the [Swift binaries](https://swift.org/download/) comes out, we should follow the following steps:

1) Install the latest binaries (Swift) on OS X and (Swift + libdispatch) on Ubuntu v15.10.
2) Test the develop branch to determine if it builds on both operating systems using the latest binaries. This includes compilation of the Kitura modules and also test modules.

If Kitura and test modules build and execute just fine, then we can proceed to update the docker image used for CI builds (we can then notify a developer that can make the necessary changes to the docker image and test the Travis CI builds). 
3) If the develop branch does not compile (KITURA AND TEST CASES), then create a separate branch from develop to make any necessary changes to build Kitura modules/packages.
4) Make sure that Kitura builds. Make sure the test cases build too.
5)