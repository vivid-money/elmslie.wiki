![Elmslie](https://user-images.githubusercontent.com/16104123/104534649-b5defa80-5625-11eb-98b6-d761623f8964.jpeg)

Elmslie is a minimalistic reactive implementation of TEA/ELM written in kotlin.  
Named after [George Grant Elmslie](https://en.wikipedia.org/wiki/George_Grant_Elmslie), a Scottish-born architect.

## Download
Library is distributed through JitPack

#### Add repository in the root build.gradle
```
allprojects {
 repositories {
    maven { url "https://jitpack.io" }
 }
}
```

#### Add required modules:
- Core - for pure kotlin ELM implementation

`implementation 'com.github.vivid-money.elmslie:elmslie-core:{latest-version}'`

- Android - for android apps only, simplifies lifecycle handling  

`implementation 'com.github.vivid-money.elmslie:elmslie-android:{latest-version}'`

- RxJava 2 - compatibility module (more info in the wiki [article](https://github.com/vivid-money/elmslie/wiki/RxJava-2-vs-3))

`implementation 'com.github.vivid-money.elmslie:elmslie-rxjava-2:{latest-version}'`  