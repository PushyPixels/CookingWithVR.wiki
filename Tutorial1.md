Heya!  This is the text tutorial for the new show!  It is currently *under construction* so please pardon the debris!

We're going to be doing VR development here, so you'll need a headset.  The instructions I've written are *supposed* to work for all commercial 6dof headsets.  That said *I do not have access to most headsets!*  So this is *only* tested using a Quest with Virtual Desktop at the moment.  If you find problems, *please* [create an issue](https://github.com/PushyPixels/CookingWithVR/issues/new) and [contact me](mailto:pushypixels@pushypixels.com) so that I can work with you to get things figured out.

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

Open unity