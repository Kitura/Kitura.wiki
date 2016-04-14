## Setting up an XCode project for your Kitura application 

1. Install the 04-12 DEVELOPMENT snapshots of the Swift toolchain    
2. Go to your project directory where you have your Package.swift file 
3. Run `swift build --generate-xcodeproj .` 
3. Open the generated project in XCode. Its name matches the name in the Package.swift file.
4. Add to both Kitura, KituraNet, and your executable (mine is TodoList) the following "Header Search Paths":
  - /usr/local/include
7. Add to both Kitura and KituraNet the following "Library Search Path"
  - /usr/local/lib
8. Change the build scheme to your runnable executable (mine is TodoList). 
   By default it is the module of the same name which won't run.
9. Run :)

## Develop iOS application and Kitura on the same workspace


