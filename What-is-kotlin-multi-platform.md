* [`What is it`](https://github.com/devrath/MultiPlatformAlchemy/wiki/What-is-kotlin-multi-platform#what-is-it)
* [`What is Kotlin Multi Platform(KMP)`](https://github.com/devrath/MultiPlatformAlchemy/wiki/What-is-kotlin-multi-platform#what-is-kotlin-multi-platformkmp)
* [`What is Compose Multi Platform(CMP)`](https://github.com/devrath/MultiPlatformAlchemy/wiki/What-is-kotlin-multi-platform#what-is-compose-multi-platformcmp)
* [`How the KMP & CMP transform the code to native specific code`](https://github.com/devrath/MultiPlatformAlchemy/wiki/What-is-kotlin-multi-platform#how-the-kmp--cmp-transform-the-code-to-native-specific-code)
* [`Limitations of KMP`](https://github.com/devrath/MultiPlatformAlchemy/wiki/What-is-kotlin-multi-platform#limitations-of-kmp)

---------

# `What is it`
* Many times, we are building applications for multiple platforms. However, the functionality remains the same across all platforms.
* Now, each platform has its own native way of building the application. Android, IOS, Windows-Desktop, Mac-Desktop, LinuxDesktop.. Etc..
* There is a common part between them that we can use across them.
* Using KMP, we can share the logic between the applications and reuse it.
 
<img width="443" height="393" alt="common" src="https://github.com/user-attachments/assets/a6a53cf4-2de4-47a4-befb-debd20d5e69c" />

* Not only does it help to write the common code in one place, but it also helps to write the tests for this shared code. 


# `What is Kotlin Multi Platform(KMP)`

<img width="435" height="525" alt="Screenshot 2025-09-21 at 11 12 22 AM" src="https://github.com/user-attachments/assets/89d07908-b4af-4733-8707-bc31c09a4d13" />

* In `KMP`, we write the business logic in a shared place, and the IOS and Android UI are built in specific platforms.

<img width="454" height="510" alt="Screenshot 2025-09-21 at 11 28 30 AM" src="https://github.com/user-attachments/assets/43d99d8c-e59c-4638-b60b-8dde3786f39a" />

* In `CMP`, we write the business logic and UI using kotlin, and we will be able to build two separate applications from it for Android/iOS, respectively.


# `What is Compose Multi Platform(CMP)`
* CMP is kind of an add-on to KMP 
* Compose itself a modern way of building UI components in Android.
* With CMP we can build for Multiple platforms also.



# `How the KMP & CMP transform the code to native specific code`

<img width="663" height="533" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/d7e41e53-be4d-4f3e-a0e4-df51fbfcc6d9" />

* In KMP transforms 
  * Android ---> ByteCode
  * IOS -------> NativeBinaries
* This is very different, for example, `Flutter` also compiles to native code, which runs on a native platform.  
* But in `Flutter`, there would be a bridge layer that translates from Flutter to native code.
* In `Flutter`, we cannot call system API's directly like how we would call in `KMP` --------------> This is the big advantage because of which we get more performant apps.


# `Limitations of KMP`
* We can only use `kotlin` libraries inside a `KMP` project.
* So if you have a Java library, it can't be used in IOS, but it can only be used for Android.




