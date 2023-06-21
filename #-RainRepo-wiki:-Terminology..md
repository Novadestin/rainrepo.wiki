Listed below is a basic explanation of some of the terms associated with the rainmeter program as well as other terms used within the community. If you don't see a term listed here that you feel should be, please let us know!

***

## - The Basics -

### What is rainmeter?
Rainmeter is a free, open-source application for Windows PCs which allows its users to display a variety of customizable skins right on their desktops. These skins can be arranged to the user's liking and used in connection with other customization elements and softwares, like wallpaper or icons and [Fences](https://www.stardock.com/products/fences/) or [AutoHotkey](https://www.autohotkey.com/), to create a beautiful and functional desktop. For a more detailed explanation, please see the Getting Started page in the docs [here](https://docs.rainmeter.net/manual/getting-started/). 

### What is a skin?
A skin is a movable, dynamic, sometimes-interactive window that appears over the Windows desktop and usually gathers and displays information of some kind. Skins come in many different sizes, styles, user interfaces, and levels of complexity depending on the choices of that skin's individual author. Every skin's [configuration](https://en.wikipedia.org/wiki/Configuration_file) is also completely open and can be tweaked, modified, or even wholly rewritten via their [.ini file](https://en.wikipedia.org/wiki/INI_file) using any text editing software. For more detailed information about skins, please click [here](https://docs.rainmeter.net/manual/skins/).

### What is a suite?
A suite has two meanings depending on where you use it. While both started out the same, over the years in the rainmeter community, suite has become synonymous with both layout and/or setup and is used simply to refer to a user's overall arrangement of skins on their desktop. However, in the past and still today on [dArt](https://www.deviantart.com/) and other sites like it, suite was/is used specifically to describe a collection of multiple skins designed to compliment each other in a variety of ways - such as a set of skins all themed in a certain design style or a collection of skins styled after a particular game. These are a few examples: [Wisp](https://www.deviantart.com/fiizzion/art/Wisp-v2-4-4-for-Rainmeter-385708923), [Luto](https://www.deviantart.com/jlynnxx/art/Luto-Suite-1-1-Rainmeter-Skin-358791753), [Amana](https://www.deviantart.com/reb70/art/amana-2011-suite-for-rainmeter-265800231), [Hi-Tech Edition](https://www.deviantart.com/hekee/art/Hi-Tech-Edition-567342033), and [Fallout Pipboy](https://www.deviantart.com/ianmelbourne93/art/Rainmeter-Fallout-Pipboy-Suite-381993354). 

### What is a .rmskin file?
.rmskin is a file type specifically made for the rainmeter program. It is very similar to a .zip file, which is how skins used to be packaged and shared. A .rmskin file allows everything to be installed automatically with a simple click and features the addition of metadata to verify the integrity of the package. A .zip file, meanwhile, requires the user to manually install the files into their [skin directory](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-the-skin-directory). You can read more about installing skins [here](https://docs.rainmeter.net/manual/installing-skins/). 

### What are the docs?
The docs, or documentation, is the main manual for the rainmeter program and also features various tips and tricks, guides, code snippets, and more. Much of the information you will find in this wiki is directly taken or paraphrased from the docs. You can read through them [here](https://docs.rainmeter.net/).

## - The Program -

### What is the manager?
The manager is the window that opens when you click the rainmeter icon in the taskbar system tray. It is used as an overall manager for skins, layouts, and other basic rainmeter settings. For a full break down, please click [here](https://docs.rainmeter.net/manual/user-interface/manage/). 

### What is the skin directory?
This is the location where all installed skins and suites are stored, with each folder housing one or more individual skins and all the files they need to work and display properly. With a standard installation, its location is: Documents\Rainmeter\Skins. It's important to know this location for a variety of reasons, including for the purpose of manually installing skins. 

### What is the @Resources folder?
Within the skin directory, inside each individual folder, there is often an @Resources folder (sometimes simply referred to as @ or resources) which holds various resources that that specific skin or collection of skins uses. These resources can include things such as images, fonts, scripts, sound files, and various .inc files (see 'what is a variable/inc file' below). For more detailed information, please click [here](https://docs.rainmeter.net/manual/skins/resources-folder/). 

### What is the settings/layout/plugins/addons folder?
All of these refer to the same general place: %APPDATA%\Rainmeter. There you will find rainmeter's settings files as well as folders for saved layouts, 3rd party plugins, and various addon programs (see note below). Within the main folder, it is of particular importance to take note of the rainmeter.ini file as it is where all of rainmeter's settings are kept. Deleting it will cause rainmeter to revert back to its initial settings and load the default illustro skins on the next startup, which can be helpful in some troubleshooting situations. 

Note: for many, the addons folder won't exist and this is because it has been [deprecated](https://forum.rainmeter.net/viewtopic.php?f=106&t=12482) since mid-2012. Some older skins from before that date still have code to use it though, so it may still appear for some users. 

### What is final vs beta?

*Note: Rainmeter has since switched to a [single version](https://forum.rainmeter.net/viewtopic.php?t=38108) of the program, so this only applies to older versions of the software!*

Final refers to the latest stable release of the program. The beta version, while being more advanced in regards to things like new features and bug fixes, can also come with unforeseen issues and new bugs that still need to be worked out before it is then released as the new final version. Despite the potential for issues however, many users and skin creators still prefer to use the beta version and you may be prompted to update when installing certain skins. 

### What is standard vs portable?

Installing the standard version of rainmeter simply means installing the program like any other and is recommend for most users. A portable installation, on the other hand, should be used when the user needs rainmeter to run from a single folder, allowing it to be easily copied to another computer or run directly from a removable drive. Using this version means no changes to the Windows registry or start menu will be made and all program, skins, and settings folders and files will remain in the selected program folder. 

When installing the portable version or changing the default installation directory, it is extremely important that the user make a dedicated folder to install rainmeter into inside the directory in which they want to install the program (ie. go to the desired directory and make a 'rainmeter' folder to install the program into). Failing to do so will cause [this](https://forum.rainmeter.net/viewtopic.php?f=14&t=34591&p=171290#p171290) issue.

## - The Components -

### What is a measure?
A measure is an object that retrieves information to be used by the skin. This information can be from your computer, a website, a text file, or some other source. Measures are one of the two major kinds of objects in a skin, along with meters. To learn more, please click [here](https://docs.rainmeter.net/manual/measures/). 

### What is a meter?
A meter is an object that defines a visual element that is displayed in a skin, such as frames, borders, backgrounds, images, text, charts, or buttons. Meters are one of the two major kinds of objects in a skin, along with measures. To learn more, please click [here](https://docs.rainmeter.net/manual/meters/). 

### What is a bang?
Bangs are action commands that control various aspects of skins and rainmeter itself. They are executed when used with action options (such as mouse clicks) in the skin. Bangs can be used to do a variety of things, a detailed list of which can be found [here](https://docs.rainmeter.net/manual/bangs/). 

### What is a variable/inc file?
This can have two meanings depending on what you're referring to. In regards to skin making, a variable is a string of text that is associated with a short, memorable name which helps in creating skins for a multitude of reasons (learn more [here](https://docs.rainmeter.net/manual/variables/)). More often than not though, the term is used to refer to .inc files, which are often used to store many settings for a particular skin or group of skins, including font color, font face, alignment, and so on.

These variables.inc files as they're commonly named are usually located in the @Resources folder of a skin and are indicated in the skin's main .ini file by using @Include (a guide can be found [here](https://docs.rainmeter.net/tips/include-guide/)). 

### What is a plugin?
A .dll file or [plugin](https://docs.rainmeter.net/manual/plugins/) is a component that enhances a program's capabilities. Plugins are required for a variety of things, including interactions with other programs such as [music players](https://docs.rainmeter.net/manual/measures/nowplaying/) and system monitoring software (ie. [HWiNFO](https://docs.rainmeter.net/tips/hwinfo/)) as well as windows components like [audio](https://docs.rainmeter.net/manual/plugins/audiolevel/) and [command line](https://docs.rainmeter.net/manual/plugins/runcommand/). 

Rainmeter comes with many plugins already builtin, but 3rd party plugins can be installed and used as well although it is important to note that these plugins are not functionally supported or maintained by the rainmeter devs. A couple popular examples of 3rd party plugins include socks-the-fox's [Chameleon](https://github.com/socks-the-fox/Chameleon) and keifufu and tjhrulz's [WebNowPlaying-Redux-Rainmeter](https://github.com/keifufu/WebNowPlaying-Redux-Rainmeter).

### What is an API?
An API is a software intermediary that allows two applications to talk to each other. Many rainmeter plugins use open APIs to allow for skins to display things like current weather conditions or data from another program. APIs are not always free to use however, and over the years, there have been some disruptions in various skin types due to APIs either shutting down or moving to a paid plan. For this reason, it is important to know how and where your skins are getting their data, in case something should change in the future. 

### What is an addon?
An addon is any piece of software, script, etc that exists separately but can also be added to a skin or suite for various additional functionality. For example, [RainRGB 4.0](https://forum.rainmeter.net/viewtopic.php?f=127&t=6215) is a popular addon for skin creators to use as it lets people easily choose colors and modifies skin variables accordingly. 

These little utilities and whatnot are often created by the skin creators themselves (which could be anyone) on an "as needed" basis and aren't shared around anywhere near as much as plugins, so many users don't even realize they exist until they spot one in a random skin's [@Resource folder](https://www.reddit.com/r/Rainmeter/wiki/terminology#wiki_what_is_the_.40resources_folder.3F) or when they get that inevitable [false positive from their antivirus](https://www.reddit.com/r/Rainmeter/wiki/faq#wiki_does_this_skin_have_a_virus.3F). 

As such, to avoid any undue panic even though the vast majority of addons are harmless: it's important to be aware of what the skins you're using are doing and of the variety of exes, scripts, markups, etc that skin creators can have rainmeter use outside of itself with the user being none the wiser. Not knowing can also cause someone to falsely associate whatever the random functionality is to rainmeter and then they blame rainmeter when something goes wrong even though it's not really the cause. 


## - This or That -

### 'Skin' or 'widget' or 'gadget'?
While technically very similar in spirit, within rainmeter, they are called skins. The term widgets is used by Android devices and/or by programs like [XWidget](https://www.xwidget.com/) and the now discontinued Yahoo! Widgets, while the term gadgets refers to Windows sidebar gadgets.

Please note that, even though some creators do add 'widget' to the name of their skins ([for example](https://www.deviantart.com/santiagolp98/art/Google-Now-Widget-for-Rainmeter-v1-0-513184343)), that is only the skin's name; what they are is still 'skins'. 

### 'Launcher' or 'dock'?  
A launcher is type of a skin that launches or opens something (be it a program, a folder, a file, etc), while the term 'dock' more specifically refers to dock programs, such as [rocketdock](https://punklabs.com/) or [winstep nexus](https://www.winstep.net/nexus.asp). Just like mentioned above though, some creators do sometimes name their launcher skins 'docks' as they were made to serve the same general purpose and/do look very similar to a dock program. 

### 'Code' or 'script'?
A script is something written in a [scripting language](https://en.wikipedia.org/wiki/Scripting_language) (like python, javascript, lua, etc) and that's very different from the configuration code rainmeter uses in both style and function. Also, as rainmeter doesn't work with many scripting languages, referring to its code as 'script' can lead to confusion.
