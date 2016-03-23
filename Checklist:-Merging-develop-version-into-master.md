1. For each repo make sure there is no commits in master to move to develop first
2. Replace `branch = develop` with `branch = master` from .gitmodules
3. Update Package.swift dependencies to new version
4. Commit changes and add new tag

### Extra for main repo
1. Remove mentioning `develop branch` in README
1. Fix version numbers in Developing Kitura applications step 3 > Now we add Kitura as a dependency for your project (Package.swift)

