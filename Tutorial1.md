Heya!  This is the text tutorial for the new show!  It is currently *under construction* so please pardon the debris!

We're going to be doing VR development here, so you'll need a headset.  The instructions I've written are *supposed* to work for all commercial 6dof headsets.  That said *I do not have access to most headsets!*  So this is *only* tested using a Quest with Virtual Desktop at the moment.  If you find problems, *please* [create an issue](https://github.com/PushyPixels/CookingWithVR/issues/new) and [contact me](mailto:pushypixels@pushypixels.com) so that I can work with you to get things figured out.

Writing these text tutorials is *exhausting* for me so don't expect them for every episode!  I'll try and open this wiki up for user edits ASAP so that more tutorials can be added in case I can't get to them.

# Tool Setup

## Unity3d
First off, you are going to need to install Unity3d version [2019.3.15f1](https://unity3d.com/get-unity/download?thank-you=update&download_nid=63841&os=Win) if you haven't already.  The tutorial should work just fine with *many* earlier versions, but if you are starting fresh, may as well start compatible!  When you install, I recommend adding the Windows Build Support (IL2CPP) module; otherwise you may get errors when you try to build on Windows, assuming you don't change the scripting backend in the settings, which will not be covered in this tutorial.

Note: if you are currently in the middle of an important Unity project of your own, *do not replace your installation of Unity3d!*  I highly recommend installing [Unity Hub](https://public-cdn.cloud.unity3d.com/hub/prod/UnityHubSetup.exe) and using that to install [2019.3.15f1](unityhub://2019.3.15f1/59ff3e03856d) (UnityHub installation link) as an independent installation.  This will protect you from the update breaking compatibility within your game project.  Upgrading a project is always a risk and a potential time-sink.

## git

While Unity is downloading, assuming you don't already have it, get [git](https://git-scm.com/download/win)!  If you no nothing about git, don't be overwhelmed by all the settings that it asks about.  Just go with the defaults.  We're on a website called "GitHub" may as well have the tools for it! <3

# Getting started

## Cloning the starter assets

Clone from [this branch](LINKMISSING)

**NOTE TO MAX:**  (May not need this step for first one) Let's set up a branch for each project, and sub-branches for the starting point of each tutorial step.  The sub-branches should be made as early as possible so that single-branch pulls pull less history.

## Starting a new project

Open Unity, or Unity Hub and create a new project.

The project we are making is intended to be as universal and future-proof as permissible, so we'll be selecting the **Universal Render Pipeline** starting package.  This will give us access to many advanced rendering features and allow us to use ShaderLab, which is a really fun way to explore shaders without having to learn to write them yourself.

Once the project is opened, you should see a scene with some carpentry tools in the editor.  It's a great reference scene to see how to set up post processing effects, but we're not going to use it for right now.  Go ahead and create a new scene by clicking the **File** menu and selecting **New Scene...** from the pulldown.  Give your new scene a name, and save it into the **Scenes** folder.  If the scene doesn't automatically open, double-click the scene in the **Project** window to open it.  The carpentry tools should disappear and you should be presented with a mostly-empty scene.

# Tutorial 1: Basic VR Input

## Getting our Head in the game

Right now, you can hit the Play ▶️ button at the top of the screen to run our "game."  You'll see nothing but a stationary horizon though.  Hit the Stop ⏹️ button after you are done checking things out.

So our first order of business is to get our head in the game.  First, we're going to enable VR.  Open the **Project Settings** window and click on the **Player** tab on the left column.  Expand the **XR Settings** 