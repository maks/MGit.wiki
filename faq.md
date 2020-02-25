# FAQs

## Why MGit?

MGit is essentially a fork of the excellent SGit app to continue development of that codebase. The reason for forking is that the [original author](https://github.com/sheimi) of SGit was no longer able to maintain the project and while [I](https://github.com/maks) took over as maintainer of the project for a period of time, after discussions with SGit's author, my preference was to continue the work in a new project and be able to publish the app on Google Play myself, thus being able to provide some sponsorship of the project by [Manichord Pty Ltd](https://manichord.com) to enable me to spend more time working on it. See next question for the projects goals.

## What are the projects goals ?

1. Quite simply to be the best Git GUI client available not just for Android but on any platform.
2. To build my goal to build an active community around MGit and encourage participation, active contributors will be invited to have write access and if it becomes big enough, MGit will be moved 
3. To also provide a usable git client for use on Chrome(books/boxes) now that Google has announced the [availability of Play on ChromeOS](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-android-apps).

As per the original project, MGit will always be free and *never* have ads.

## How can I contribute ?

Contributions of all kinds are most welcome! If you are able to do Android development fork from this [repo](https://github.com/maks/MGit), create a new branch, commit your changes and then send a pull request against the *master* branch of this repo.

If you are not a developer, other contributions such as translations, documentation, bug reports, feature requests and helping answer other users questions are all most welcome too!

## Where can I discuss all things MGit?

A chat room has been set up on Gitter.

[![Join the chat at https://gitter.im/MGit-Android/Lobby](https://badges.gitter.im/MGit-Android/Lobby.svg)](https://gitter.im/MGit-Android/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## Server Authentication

### How can I use a server with SSL using Self-Signed Certificates?

Adding a root certificate for a self signed certificate is done at the OS level on Android. 
Instructions for how to do it for Android 4 on-wards can be [found here](http://stackoverflow.com/a/22040887/85472)
 
### How can I login to Github when I have 2 Factor Authentication enabled?

If you are using 2FA on Github you will need to use a Personal Authentication Token as your password, please see the [Github docs for more details on how to generate a token](https://help.github.com/articles/providing-your-2fa-authentication-code/#when-youll-be-asked-for-a-personal-access-token-as-a-password).


### How do I use a SSH certificate?

Using ssh with a private key **with no password**, the url syntax is: 
`git@github.com:username/my-repo-name.git`

The "local path" is the folder name that the repo will get **within** the set root folder for MGit's repos. This can be changed in MGit's settings.

Importing a private ssh key can be done in MGit's settings also. Unfortunately the UI is not very good at the moment, what you need to do to select the private ssh key file is press the menu button:

![mgit-ssh](https://cloud.githubusercontent.com/assets/71999/23107724/8a436d8e-f756-11e6-8694-752f0e5f063a.png)

then navigate to the file in your devices file-system and click on it to select it, If you accidentally add an incorrect file, you can remove it from the list of private key files but long pressing on it and then pressing the delete (rubbish bin) menu item.

Unfortunately MGit does not yet support SSH private keys that are password protected but I've bumped that issue to the top of my todo list (#66) as its been so widely requested.

You can also use a username & password with SSH, but in this case you need to include the username in the URL (there is an outstanding issue to fix this also #41) so the syntax you need for that is:
`ssh://username@server.com/path/to/repository`


## I don't have access to or want to use Google Play, can I install MGit another way?

Yes you can [install MGit from F-Droid here](https://f-droid.org/en/packages/com.manichord.mgit/)