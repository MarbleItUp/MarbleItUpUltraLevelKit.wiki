Marble It Up! Ultra level files are created using the Unity editor. Below is a quick guide to getting the program up and running.

# Step 1: Install Unity

### Unity Hub

Navigate to https://unity.com/download and download Unity Hub for your operating system.

### Unity Editor

Once Unity Hub is installed, navigate to https://unity.com/releases/editor/archive and download the `Unity 2020.X` editor using the "Unity Hub" button. Do not install a version other than 2020! At the time of writing, version `Unity 2020.3.48` is guaranteed to work.

### Unity Project

After installing the editor, you will need to create a 3D project. It can be named anything!

![create_project](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/3783ef8c-9a40-4b54-9531-c84cbcc4f75a)

### Project Settings

Now that your project is open in the editor, there are a few settings that should be changed.

Go to `Edit -> Project Settings -> Quality` and change `Shadows` to `Disable Shadows`.

Go to `Edit -> Project Settings -> Player -> Other Settings` and change `Lightmap Encoding` to `Normal Quality`.

This may seem counterintuitive, but these settings will result in a better image when baking [lightmaps](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/wiki/Lightmap-Settings) later on.

![project_settings](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/626236f8-5738-4147-9e31-e534f16f353d)

# Step 2: Install Required Packages

Before the Level Kit can be used, there are a few packages to manage in the Package Manager, found at `Window -> Package Manager`.

First, **uninstall the** `Timeline` **package since it causes compile errors with the Level Kit.**

![uninstall_package](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/fab3048b-ff94-4434-a55b-e99c89b5a1f9)

Next, click the top-left dropdown, select `Unity Registry`, and install the package named `ProBuilder`.

![package_all](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/f8e6b7ca-013e-4100-8245-546a05fbd7a7)

Although not required, it is recommended to also install ProGrids -- unfortunately, this package is hidden by default.

Go to `Edit -> Project Settings -> Package Manager -> Advanced Settings` and check `Enable Preview Packages`.

In the Package Manager window, you will now be able to install the package named `ProGrids`.

# Step 3: Install the Level Kit

Download the latest Level Kit package from the [releases](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/releases) page.

In the Unity editor, go to `Assets -> Import Package -> Custom Package...` and select the Level Kit package.

![import_package](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/assets/4633541/82efa15f-df2a-45f5-8529-b1bd26eb9082)

In the Import window, select `Import` with all assets checked. This process may take a few minutes.

Once complete, you should see a new menu bar item called `Marble It Up` -- if so, the Level Kit has been successfully installed!

Refer to the [wiki page](https://github.com/MarbleItUp/MarbleItUpUltraLevelKit/wiki) for tutorials regarding level building, lightmapping, and more.