## Setting up an XCode project for your Kitura application 

Currently, you can build Kitura-based applications in XCode. This gives you features such as debugging, autocompletion, and syntax checking. The Swift package manager has the ability to generate XCode projects by reading your Package.swift file. It will automatically set up several targets that will be built using XCode- note that when XCode builds the project it is not using `swift build` rather using its normal build process. 

Although the generation of XCode projects are almost perfect, Kitura uses C module maps that try to locate C header files, http-parser.h and curl.h using relative paths. Homebrew is typically used to install these libraries, and they will be located at `/usr/local/include` and `/usr/local/lib`. We need to add some search paths to XCode so that it can find these files. 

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

**Note, there seems to be many changes between Swift 3.0 and Swift 2.2 in regards to UIKit and other libraries one uses in iOS development.**

1. Follow the above instructions for creating an XCode project for your Kitura-based backend application. ./TodoList-server.xcodeproj
2. Create a new iOS project and sources in a new subdirectory ex. `client/TodoList-ios.xcodeproj`
3. Create a new Xcode workspace in the root of your directory `./TodoList.xcworkspace` 
4. Open up finder and drag and drop your TodoList-server.xcodeproj and TodoList-ios.xcodeproj to your workspace.
5. Be sure to choose to create new references to these projects and sources, but do not actually copy the files in the filesystem.
6. Select the scheme you wish to build the server and the client respectively.
