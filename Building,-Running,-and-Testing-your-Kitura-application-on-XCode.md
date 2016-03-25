
# Setting up XCode

1. Install both the 03-15 and the 03-01 DEVELOPMENT snapshots    
2. Go to your project directory and run `swift build --generate-xcodeproj .` (make sure this swift-build is the 03-15 version)
3. Open the generated project in XCode
4. XCode->Preferences->Components select 03-01 Toolchain
5. Change the "Runpath Search Paths" on your executable from 03-15 toolchain to directory where 03-01 toolchain exists
6. Add to both Kitura, KituraNet, and your executable (mine is TodoList) the following "Header Search Paths"
        - ${SRCROOT}/Packages/CCurl-0.0.1
        - ${SRCROOT}/Packages/CHttpParser-0.0.1
        - /usr/local/include
7. Add to both Kitura and KituraNet the following Library Search Path: /usr/local/lib
8. Change the build scheme to your executable (mine is TodoList)
9. Run :)
