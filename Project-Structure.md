## `SourceSet`

<img width="1060" height="1407" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/3c2f6ad1-f4c0-49dd-9d93-8f6bf63bbe36" />

* A source set is nothing but a container of code.
* Here, we can say for a specific platform, or more like a specific use case.
* Here you can see,
  * `androidMain` ---> For Android
  * `iosMain` -------> For IOS
  * `commonMain` ----> For code that is common for all platforms (Usually the largest in CMP, it includes UI also)
  * `jvmMain` -------> For Desktop

## `composeApp` ----> `App Level: build.gradle.kts`
* It is the central place where we manage the build system.