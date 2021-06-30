Here's a couple tips for library development:

## Local development
To quickly modify library sources alongside your project do this:  

- Add library as git submodule  
In terminal run `git submodule add git@github.com:vivid-money/elmslie.git elmslie` 
- Add this library as an included build  
In `settings.gradle` add this line: `apply from: "gradle/elmslie_dev_mode.gradle"`  
- Enable dev mode  
In `local.properties` add this line: `elmslie.dev.mode=true`  

After this dependencies to Elmslie will be replaced with source code localed in `elmslie` directory

## Publishing
To publish the library:
- open the [Actions](https://github.com/vivid-money/elmslie/actions) tab 
- Select "Publish library release" workflow
- Click "Run workflow"
- Enter Github api token (it must have "repo" and "workflow" scopes)
- Enter new library version
- Click run
- Wait until the action will complete successfully
add `github.api.token` with github api token with `repo` scope to `local.properties`  
Then run `./sh/release.sh $NEXT_LIBRARY_VERSION`