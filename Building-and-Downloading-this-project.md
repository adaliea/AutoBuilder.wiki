# Before you start

## If you just want a compiled build
### Releases (Stable)
1. Ensure that you have Java 11 or newer installed on your computer
2. Head to [this link](https://github.com/FRC3476/AutoBuilder/releases)
3. Expand the assets menu
4. Download the jar file
5. You should now be able to double click the jar and run it!

### Actions (Bleeding Edge)
1. Ensure that you have Java 11 or newer installed on your computer
2. Click Actions at the top of the page or visit this link: https://github.com/FRC3476/AutoBuilder/actions/workflows/gradle-build.yml
3. Find the latest (closest to the top) action that has `Run Gradle on Push` and click on the bold title next to it

![image](https://user-images.githubusercontent.com/59785640/168849224-e5266e2b-d283-4f7f-a51b-5eab57553118.png)


4. At the bottom, there should be a text that says Artifacts, with a size next to it
5. Click the bold text labeled "build-artifacts" to download a zip containing the built jar
6. You should now be able to double click the jar and run it!

## Notes
**These instructions are based off of [https://libgdx.com/dev/setup/](https://libgdx.com/dev/setup/)**

The instructions assume you want to use InteliJ Idea. If you don't want to you can follow the instructions in the link above.
Note: You will need to use Java 11+, and can skip the generating a project part.


# Setting up your IDE
I used InteliJ IDEA while working on this project, and I recommend you also use InteliJ IDEA if you will be editing the code.

This project uses JDK 11+: there are different distributions, but [Adoptium](https://adoptium.net/?variant=openjdk11&jvmVariant=hotspot) should fit your needs.

At the moment, libGDX projects do not work with JDK 16, as Gretty does not yet support Gradle 7. As a consequence, you are advised to use JDK 11-15!

IDE itself: [InteliJ IDEA](https://www.jetbrains.com/idea/download/) (the “Community” edition is sufficient).

# Importing the Project
1. In IntelliJ IDEA, you can choose to open the build.gradle file and select “Open as Project” to get started.
2. You may need to refresh the Gradle project after the initial import if some dependencies weren’t downloaded yet.
   In IntelliJ IDEA, the `Reimport all Gradle projects` button is a pair of circling arrows at the top left in the Gradle tool window, which 
   can be opened with `View -> Tool Windows -> Gradle`.

# Getting it Running
1. Extend the Gradle tab on the right sight of your window:

    ![](https://libgdx.com/assets/images/dev/idea/3.png)

2. Expand the tasks of your project and then select: `desktop -> other -> run`.
## Alternatively, you can create a run configuration:
1. Right click your DesktopLauncher class

    ![](https://libgdx.com/assets/images/dev/idea/0.png)
3. Select `Run DesktopLauncher.main()`. This should fail with missing assets, because we need to hook up the assets folder first.
Open up Run Configurations
4. Edit the Run Configuration that was just created by running the desktop project and set the working directory to point to your `core/assets` folder
5. Run your application using the run button




