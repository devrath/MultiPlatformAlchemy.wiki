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