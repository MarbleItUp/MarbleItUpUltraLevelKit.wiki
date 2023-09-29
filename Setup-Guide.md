Marble It Up! Ultra level files are created using the Unity editor. Below is a quick guide to getting the program up and running.

# Step 1: Install Unity

### Unity Hub

Navigate to https://unity.com/download and download Unity Hub for your operating system.

### Unity Editor

Once Unity Hub is installed, navigate to https://unity.com/releases/editor/archive and download the `Unity 2020.X` editor using the "Unity Hub" button. Do not install a version other than 2020! At the time of writing, version `Unity 2020.3.48` is guaranteed to work.

### Unity Project

After installing the editor, you will need to create a 3D project. It can be named anything!

![create_project](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/fbf9f37f-d801-427b-a228-4d4143f1c5b7)

### Project Settings

Now that your project is open in the editor, there are a few settings that should be changed.

Go to `Edit -> Project Settings -> Quality` and change `Shadows` to `Disable Shadows`.

Go to `Edit -> Project Settings -> Player -> Other Settings` and change `Lightmap Encoding` to `Normal Quality`.

This may seem counterintuitive, but these settings will result in a better image when baking [lightmaps](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/wiki/Lightmap-Settings) later on.

![project_settings](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/09395cb0-84e8-4528-9875-98958083fadc)

# Step 2: Install Required Packages

Before the Level Kit can be used, there are a few packages to manage in the Package Manager, found at `Window -> Package Manager`.

First, **uninstall the** `Timeline` **package since it causes compile errors with the Level Kit.**

![uninstall_package](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/e8328948-d897-4555-aba1-ded169e7e67e)

Next, click the top-left dropdown, select `Unity Registry`, and install the package named `ProBuilder`.

![package_all](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/2ba116c7-d465-4e13-827a-7e40394efb9d)

Although not required, it is recommended to also install ProGrids -- unfortunately, this package is hidden by default.

Go to `Edit -> Project Settings -> Package Manager -> Advanced Settings` and check `Enable Preview Packages`.

In the Package Manager window, you will now be able to install the package named `ProGrids`.

# Step 3: Install the Level Kit

Download the latest Level Kit package from the [releases](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/releases) page.

In the Unity editor, go to `Assets -> Import Package -> Custom Package...` and select the Level Kit package.

![import_package](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/d0c8c2f9-f480-4e89-9aa1-c3b0b53240f2)

In the Import window, select `Import` with all assets checked. This process may take a few minutes.

Once complete, you should see a new menu bar item called `Marble It Up` -- if so, the Level Kit has been successfully installed!

Refer to the [wiki page](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/wiki) for tutorials regarding level building, lightmapping, and more.