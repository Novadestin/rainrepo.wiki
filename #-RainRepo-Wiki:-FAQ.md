**This page is a WIP, please be patient!**

Welcome to the RainRepo FAQ. Below you will find many of the most basic and frequently asked questions about rainmeter as well as some general answers to them. Be sure to check back every so often as new FAQ's will be added as needed, and if you see a question that is not include, but feel should be, please let us know! Please also get in touch with us if you feel you know a better, more thorough answer to any question already included. 

***

## - About Rainmeter -

### ‣ Is rainmeter compatible with this program? 
> The answer is almost certainly yes. To date, there's been nothing rainmeter wasn't generally compatible with as far as we know of. However, it is important for users to be aware that multiple programs occupying and trying to command the same space (in this case, the desktop) *may* potentially cause some very minor/rare compatibility hiccups such as skins momentarily [flickering](https://gfycat.com/cooperativeeachfluke) and/or [flashing forward](https://i.gyazo.com/4e8765bfa57f0ad089a798120f58061a.gif) above other windows when doing something like clicking on the desktop or using WIN+D. Such issues can never truly be "fixed" though as each case is unique to the individual user and their specific computer setup.


### ‣ Is rainmeter a coinminer?
> With the release of rainmeter 4.5, came concerns that the rainmeter exe was being flagged by virustotal as a coinminer. There's no need to worry though as the flag was a false positive and likely caused by a mix up between the "corporate name" Rainmeter uses in the certificate used to "sign" binary files and a Brazilian bitcoin exchange company with a similar name (more details from a dev [here](https://github.com/rainmeter/rainmeter/issues/272#issuecomment-908090633)).

> However, if that explanation isn't enough for you, than the rainmeter devs would also like to remind everyone that rainmeter is [open source](https://github.com/rainmeter/rainmeter), so anyone and everyone is free to scrutinize the code as much as they wish. 


### ‣ Rainmeter is crashing. What do I do?
> When rainmeter crashes on startup, the cause is almost always a “bad” skin - not bad as in malicious, but rather perhaps the skin is not set up correctly, an edit somehow broke it, it's outdated, can’t run properly on your system, is using a plugin that’s causing errors, etc. The general fix for this is simple: prevent rainmeter from loading that skin when it starts up. But, before getting into that, you’ll want to make sure that that is the issue in the first place (note: the following can be skipped if you feel you know which skin is causing the problem). 

> Start by navigating to your %AppData%\Rainmeter folder and either renaming or copy/pasting the rainmeter.ini file somewhere else. This file is where your overall settings are stored and, upon restarting rainmeter, the program will generate a new file thus causing rainmeter to act similar to how it would if you just installed it. The default illsutro suite will appear on your screen if all goes well and, if rainmeter behaves normally afterwards, than a skin was the cause. If not, than it‘s more likely that something non-rainmeter related is to blame. Dev jsmorley has laid out a basic guide [here]( https://forum.rainmeter.net/viewtopic.php?t=27981) on what to try next, but as we don’t want to get into more generalized computer help here, we’re just going to focus on the rainmeter* part for this FAQ. 

> So, assuming the issue was fixed by doing the above, the next step could be easy or a bit time consuming. It’ll be easy if you know which skin/suite is the troublemaker as that just entails you removing its config folder from your [skin directory](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-the-skin-directory) - most people tend to know which one it is as they were either editing a skin or had just installed and loaded one before the issue started occurring. If you’re unsure though, the only way to find out is to take the time and check each one. This can be done in batches by first returning your old rainmeter.ini file to its proper place and then removing some skins from your directory to a temporary location. Restart rainmeter and, if it starts up fine, than you know it was one of the config folders that you removed. If not, than the folder is still in the skin directory for rainmeter to use. The idea is to start big and go smaller and smaller with your batches in order to narrow things down to a specific folder. 

> Once you’ve discovered the skin/suite that's causing the problem, simply remove that folder, add everything else back into the directory, and restart rainmeter. Diagnosing exactly why a particular skin/plugin/etc is causing rainmeter to crash is a completely separate issue though, so we’ll leave that for other FAQs and posts to answer. 

> Special Note: Rainmeter crashing can potentially be confused with simply not having any skins loaded as some newer users might not know that rainmeter's [manager window](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-the-manager) can be accessed via an icon in the system tray and may attempt to click the program's exe file (or a shortcut to it) with no results (it "won't start" because it's already running). It's very simple to differentiate the two however, as the tray icon will disappear on mouseover if rainmeter has crashed. If access to the system try is not possible, for whatever reason, than checking if rainmeter is running in the task manager also works. Added note: confusing the program's exe file with the exe installer file can also happen due to similar naming (rainmeter.exe vs rainmeter[version #].exe), but clicking on the installer should only cause the setup window to open, thus making it very clear what it is. As every computer is different though, there is always a chance that clicking on either while rainmeter it already running could _potentially_ cause rainmeter to crash, so it's recommended to always check the system tray and the task manager first if you're unsure. 

> \* Some more complex suites make use of multiple [addons](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-an-addon) to give rainmeter more functionality than it would have on it's own and, because many users aren't readily aware of these addons or their usage, issues related to them are often confused as issues with rainmeter itself. Bearing that in mind as well as the fact that these addons are usually custom made and can run the gamut of both size and scope, it's typically more beneficial to ask for help from the original creator when a problem comes up. Often times, these suites/skins will already have a specialized place for discussion (like github or discord) which, who knows, very well could've already solved the issue your trying to fix. 


### ‣ Can I speed up rainmeter's load time?
> Two things can bog down rainmeter's startup time, but only one of them is related to the program itself. That one being that, over time, the rainmeter.ini file located in your AppData\Roaming\Rainmeter folder can become quite extensive as it saves data for every skin you've ever loaded. Removing the old/unused entries from that file will lead to rainmeter loading faster as there isn't as much too load in the first place. 

> Now, deleting things manually could potentially be very time consuming depending upon the number of entries that need to be removed, but thanks to user eclectic-tech, here's a much faster method: save a layout of your current setup, making sure that the box to "exclude unloaded skins" is checked, and then immediately load that layout afterwards. This will clear the rainmeter.ini file and leave only the [Rainmeter] section (belonging to the program itself) and whatever skins were included in the layout. 

> As for the second thing (which is also the one most people are referring to), that is solely a windows issue and has nothing to do with rainmeter (thus we do not cover it here). Starting with windows 8, Microsoft adding a 'startup delay' for all programs in order to allow windows stuff to finish loading first. Efforts to adjust/change this delay usually require editing of the computer's registry, which can be dangerous if you don't know exactly what you're doing (and/or if you don't remember that you've done it later on). As such, if this is something you wish to do, than feel free to look into it elsewhere, but please do so with extreme caution. 


## - About Skins: General - 

### ‣ Does this skin have a virus?
> Anything customization related is very often the victim of false positives and rainmeter skins are no exception. This is not due to the skin ini files themselves however, but rather is almost always because of small addon exes that might also be included in the package - most frequently [RainRGB 4.0](https://forum.rainmeter.net/viewtopic.php?t=6215), a widely used color picker utility created by one of the rainmeter devs. These exes get flagged as "malware" all the time solely because of the scripting language (autoit) they're usually written in. 

> Malware is an umbrella term that covers any type of potentially malicious software without regard for the context of how it works, what its intent is, or how it's shared. Now, most would remove the 'potentially' from that sentence, but it's included here because it's an important distinction in cases regarding customization. Basically, the scanner doesn't care about anything other than "autoit bad" simply because it can *potentially* be used for naughty things therefore literally anything using it gets flagged regardless of if it's legitimately bad or not. Remember, this is a computer program doing the checking, not a living person who can make the distinction between actual malware and a random color picker utility someone made for a small internet community. 

> Bottom line, it's very important to remember that, while it is good to be aware of such things, taking any sort of "virus" warning as instant gospel is not only unhelpful but can also lead to a lot of wasted time and undue stress. Things can get flagged for any number of reasons, both legitimate and downright ridiculous (for example: "I don't know what this is, therefore it gets flagged"), so it's important to research and verify things first rather than panicking. Knowing what you're doing/getting into will always be better than any sort of vague alert on virustotal (which is what usually happens here). Really, if it's something that has a community behind it (as rainmeter does), I wouldn't worry too much. 

> If you're truly concerned though and couldn't find any relevant information on the skin's download page, than you can always use the following steps to verify what specifically is causing the alert:

> 1. Change the file extension from .rmskin to .zip (.rmskin files are just glorified .zip files, so this won't hurt anything).

> 2. Unpack the .zip file and check to see what's included (browsing the files won't do anything, just don't start opening things until you're sure).

> 3. If you find something like RainRGB 4.0 (usually in the @Resouces folder), than you have your answer; or, you can scan each individual item to find exactly which file is getting flagged so that you can research it.


### ‣ What do I do with skins that come in a zip file?
> Rainmeter skins come in two formats: [.rmskin](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-a-rmskin-file) files and .zip files. For many older users, getting a .zip file is no big deal, but newer users might not know what to do with them as most skins are packaged as .rmskin files these days. 

> The distinction is really very simple: .rmskin files will install everything automatically, while .zip files must be installed manually. What that means is that the user will need to extract the contents of the .zip file and then manually place those contents in the correct spots for rainmeter to access them. Skin files would be placed in the [skin directory](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-the-skin-directory), layouts in the [layout directory](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-the-settingslayoutpluginsaddons-folder), and so on. Once finished, simply hit refresh all in the [manager](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-the-manager) and the skin will appear in the list of available skins. 


### ‣ Why does this skin cover Windows elements like native shortcuts and/or the taskbar?
> It's important to understand that rainmeter is a program just like any other and that it does not change or subvert standard Windows behavior in any way. [Skins](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-a-skin) are not actually on/a part of 'the Windows desktop', rather they are application windows that appear *over* the desktop just like anything else, thus they will always appear over top native Windows elements. The positioning options you see upon right clicking are relative to other skins/application windows and *not* Windows elements, which are basically on their own completely separate level. There is no way to "fix" this behavior as there's nothing here to fix; both programs are behaving exactly as they should. 

> With that said though, technically speaking, the taskbar does have a little more give to it than shortcuts, but you will also forever be fighting with it. As developer jsmorley [explained](https://forum.rainmeter.net/viewtopic.php?t=15896#p89039) on the forums: 

> > Rainmeter can set a skin behind or in front of the taskbar, but Windows will move the taskbar to the front or back of the skin (which Windows just sees as an application window) based on its own rules and as it pleases. Rainmeter has no control over this, as in the Windows world, the routines that control the taskbar have absolute priority. 

> Meaning, as far as the taskbar goes, rainmeter does give you the ability to *temporarily* set something behind the taskbar, but as stated, Windows will inevitably change things as it sees fit - and, yes, this applies to both hidden and non-hidden taskbars. With a small skin that doesn't cover much of the taskbar, you can just click some empty space on the taskbar to bring it forward and thus move the skin back (which will, undoubtedly, very quickly become annoying to always have to do), but for larger skins that, say, cover the entire bottom of the screen and are higher than the taskbar, a quick click to change focus around becomes impossible and you're left with no way to access the taskbar without moving/unloading the skin (one of the main reasons why it's never recommended to use fullscreen type skins).

> The one and only thing you can do here is to simply leave space so the elements are not covered (ie. measure the skin to be high enough from the bottom of the screen to not cover the taskbar). Yes, that does somewhat "ruin" things for some design wise, but that's just how it is. Depending on what you're trying to accomplish, there might be ways to play around a bit, but just remember that the taskbar (and Windows) will always win. 


### ‣ Why do my skins disappear when I use Windows' "show desktop" feature?
> Important context for this question can be found in "[Is rainmeter compatible with this program?](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-Wiki:-FAQ#-is-rainmeter-compatible-with-this-program)" and "[Why does this skin cover Windows elements like native shortcuts and/or the taskbar?](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-Wiki:-FAQ#-why-does-this-skin-cover-windows-elements-like-native-shortcuts-andor-the-taskbar)", but originally speaking, rainmeter didn't have any sort of functionality to prevent it from being minimized just like any standard window would be. Over time though, small [addons](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-an-addon) were made for this and eventually the feature was incorporated into rainmeter itself. 

> But, as with all things in the computer world, nothing is perfect 100% of the time and this particular feature can be "broken" by a wide range of things. A lot of "fixes" have been suggested over the years, but as each computer setup is different, there's no one fix that will work for everyone all of the time. User Active Colors has taken the time to write up a great starter guide on things to try if you run into this issue [here](https://forum.rainmeter.net/viewtopic.php?t=38833&sid=7f34005e899f8d1e54ff2c488cbb14ee), but it's important to note that even something as basic as which version of Windows you have could be what's causing the problem. 

> Bottom line, it's one of those "you'll just have to play around and see" kind of issues. There are certainly things you should try first, as mentioned in the guide above, but that doesn't necessarily mean something in that guide will solve the issue for everyone. If you do happen to find a solution to your problem not mentioned in the guide though, than please be sure to share it so that others can test it out as well!


### ‣ How do I find the file path for a Windows App?

> Windows apps, both those that come preinstalled and those from the Microsoft store, are designed and run differently from standalone programs. Many, if not all, are run within a sandbox and so don't feature an accessible file path unless you tell Windows to create one via either of the following two methods: 

> > 1. Paste `shell:::{4234d49b-0245-4df3-b780-3893943456e1}` into a folder's address bar and locate the app you want (for example, 'Calendar'). Right click on it and create a shortcut on your desktop. (Small but important note: this is what you paste on W10; the above sequence of letters/numbers might have changed for W11.) 

> > 2. Open your start menu and find the app in the programs list. Click and drag it onto your desktop to create a shortcut. 

> Now, unlike other shortcuts, you cannot see the full target of these shortcut files in their properties, but you don't need that information anyways. All you need to know is that these new shortcuts are [.lnk files](https://fileinfo.com/extension/lnk); from there, you can simply place the shortcuts somewhere to save and then use that file path in a skin (for example: `C:\Users\Username\Desktop\Calendar.lnk`).


### ‣ How do I change the font used in this skin?
> There are two ways to change the font used in a skin and it all depends on if you want to install the font or not. The first method is very easy and straight forward: install the font and then change the [FontFace](https://docs.rainmeter.net/manual/meters/string/#FontFace) option in the skin (sometimes it's in the skin's ini and sometimes it's in a variables file somewhere). The second method is very similar to the first, however instead of installing the font, you simply place the font file (can only be .ttf or .otf) in the skin's @Resources\Fonts folder (or create one if not already present) and then continue as you would in the previous method. Once you've updated things, be sure to save and refresh!

> Using [Mond](https://www.deviantart.com/apexxx-sensei/art/Mond-762455575) as an example (since it gets asked about *all. the. time.*), the font shown in the preview image does not come with the skin, so users must use one of the above methods to get the same affect. The font, Anurati, is linked in the dArt description (it could not be included with the skin due to licensing), so all one has to do is download it and then either install it or place it in the proper location. Once that's done, you actually don't need to do anything with this particular skin (aside from the required refresh) as the code is already set up for the Anurati font, but for the sake of the example, you would just need to change the FontFace value under [MeterDay] in the clock.ini file. 

> Important note: the [@Resources](https://docs.rainmeter.net/manual/skins/resources-folder/) folder **must be in the root config**. That means, using the same example skin as above, the Mond folder must be in the main skin directory and the @Resources folder must be inside of that main Mond folder (this is how it installs). If you place the Mond folder inside another folder or do the same with the @Resources folder, than things will break (more than just the font too fyi). 

> It's also important to be aware that the file name of a font is *not* always the same as the font name, and it's the actual font name that you need to place as the value. Even something as simple as a file name reading "Font-Name" when the real font name is "Font Name" can cause a default font to load in the skin instead of the font you're trying to use, so be sure you have the right details before you start editing. If you're unsure though, you can verify a font's name by simply opening the font file and checking the font name [listed at the top](https://imgur.com/zd7WAWb) and/or by using the dp4 Font Viewer (which provides a lot more data) linked at the bottom of the guide listed below. 

> For more information, check out the [fonts guide](https://docs.rainmeter.net/tips/fonts-guide/) in the docs. 


### ‣ Why is this skin showing gibberish instead of text?
> This question often gets asked when someone, say, wants to include Russian or perhaps Korean text in a skin. If the skin's file isn't [encoded](https://en.wikipedia.org/wiki/Character_encoding) correctly though, the text will just appear as gibberish called [mojibake](https://en.wikipedia.org/wiki/Mojibake). To ensure that all languages are displayed correctly, it is important to make sure that your skin files are encoded properly. To do that, please read thru this handy guide here: [Unicode in Rainmeter](https://docs.rainmeter.net/tips/unicode-in-rainmeter/). It covers the rainmeter program, the webparser, and lua scripts. 


### ‣ Why do my skins move/not move when I disconnect a monitor/change resolution?
> Rainmeter treats all connected displays as one singular 'virtual screen' and allows users to move a skin anywhere within, and even outside of*, its limits. Like anything else however, it cannot keep skins loaded on something that doesn't exist - in this case, a disconnected laptop or external monitor. As such, when you disconnect a display, you are effectively changing the size of that virtual monitor space which, in turn, causes rainmeter to adjust things accordingly by moving all skins to a place where they can still be displayed - usually in a none to desirable location.

> The only solution to this behavior, in regards to rainmeter, is to create multiple layouts and then load them as needed for whatever configuration you have in the moment. From there, you can simply change the layout via the rainnmeter icon in the system tray or you could set up something more elaborate. A few options include:

> 1. Use a layout switching skin; [this one](https://www.deviantart.com/hiwouterhere/art/Lay-Out-Launcher-680973468), for example. 
> 2. Create desktop shortcuts for different layouts; example code [here](https://docs.rainmeter.net/manual/bangs/#LoadLayout).
> 3. Setup the [Hotkey plugin](https://forum.rainmeter.net/viewtopic.php?t=18849) or an [AutoHotkey](https://www.autohotkey.com/) script.
> 4. Use the [addon](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-an-addon) [SwitchMon](https://forum.rainmeter.net/viewtopic.php?t=14487).
> 5. Make a 'controller' skin or add the code for one to a skin (said skin must be in both layouts).

> Below is a piece of example code shared by user Cadrell for a controller skin designed with changing resolutions in mind: 

>     Here's the guts of the controller. A meter is needed to make it a complete skin, even if that meter has W=0 & H=0. The meter is just required to exist, not be visible.
>    
>     [Variables]
>     LargeWidth=2736
>     SmallWidth=1920
>     OldSize=1920
>     
>     [LayoutSelector]
>     Measure=Calc
>     IfConditionMode=1
>     IfCondition=(#OldSize#<>#SCREENAREAWIDTH#) && (#SCREENAREAWIDTH#=#LargeWidth#)
>     IfTrueAction=[!WriteKeyValue Variables OldSize #LargeWidth#][!LoadLayout "Big Screen"]
>     IfCondition2=(#OldSize#<>#SCREENAREAWIDTH#) && (#SCREENAREAWIDTH#=#SmallWidth#)
>     IfTrueAction2=[!WriteKeyValue Variables OldSize #SmallWidth#][!LoadLayout "Small Screen"]
>     DynamicVariables=1

> Now, if you're switching between monitors of different sizes (or simply changing your resolution), than the above solutions to reposition skins will also work, however [RainRez](https://forum.rainmeter.net/viewtopic.php?t=10471) can then be added to the list of available options as well.

> \* This is referring to rainmeter's '[Keep On Screen](https://docs.rainmeter.net/manual/settings/skin-sections/#KeepOnScreen)' option, which many users misunderstand. That setting is for forcing skins to stay within the boundaries of the monitor screen they are on; it does nothing to keep a skin loaded where it cannot possibly be loaded in the first place.  


## - About Skins: Specific -

### ‣ Why does this CPU (etc) skin show something different than the window’s task manager?
> When people compare their CPU (etc) skin(s) to the value(s) shown in the task manager and see they don't match perfectly, the majority will assume rainmeter is “wrong” because, well, it’s the task manager after all. Perhaps the skin just needs to be updated, perhaps it’s [only reading one core](https://docs.rainmeter.net/manual/measures/cpu/#Processor)… the truth, however, is that both values are correct in their own way and it (mostly) all comes down to what/how things are being measured to determine the value(s) you're seeing.

> SilverAzide (a well-known and respected creator) explained things in detail [here](https://forum.rainmeter.net/viewtopic.php?t=38126#p195655), but the basic take away is that windows changed things up a few generations ago (with a newer method that sometimes doesn’t really make sense to people) and rainmeter (among other programs) simply stuck with the prior method. This difference, obviously, results in different values appearing under the same heading. But, as SilverAzide says, "The important thing to note is all these numbers are "correct", it just depends how you want to measure "Usage"."

> Lastly, just to save people from having to asking: no, rainmeter is not likely to update it's current method to match windows. 


### ‣ This weather skin is broken, what do I do?
> Weather skins, along with music skins, have long been at the top when it comes to the skins that break the most often. But, while there may be other issues with weather skins that come up in the future as who provides what data and how changes, the most frequent answer to this question is: either switch to a newer weather skin or update the one you want to use to a different service provider, API key, or [RegExp](https://en.wikipedia.org/wiki/Regular_expression). 

> More information on the '2020 weather skin apocalypse' and a list of working weather skins (at the time the post was made) can be found [here](https://forum.rainmeter.net/viewtopic.php?t=34689), but basically, the popular service that many skin creators used to pull weather data from shut down, thus breaking any weather skins that used it (which, at the time, was most of them). And, before you ask, dev jsmorley sums things up perfectly: "The answer to that starts with "You will need to almost entirely re-write it", and ends with "No, we won't do it for you."" 

> Since that event though, several members on the forums have come together to create [this tutorial](https://forum.rainmeter.net/viewtopic.php?t=36016) to make it easier for people to make/edit weather skins. This method also relies directly on weather.com, thus making it a bit more stable (unless they suddenly decide to change the API key of course, see below). If, however, you're not interested in making your own skin or what to use one that relies on a different service, than the best thing you can do is to *always* check if there's an update available for the skin you want to use as well as read any descriptions and/or comments on the site you downloaded it from (and never use visualskins!). Doing so could very well save a lot of time and hassle, but there's an equally good chance you'll have to fix things yourself too, so be prepared for both eventualities. 

> **AMENDMENT 1:** For weather skins that use weather.com as a source, please [click here](https://www.reddit.com/r/Rainmeter/comments/s146bp/weathercom_skins_not_working_fix/) to learn about the new API key issue affecting them. While this key may also change again in the future, skin creators are working on ways for their skins to update things on their own, so hopefully it won't be an issue even if it does. (Note: 'wxdata.weather.com', which is the service that shut down, is *not* the same thing as skins using 'weather.com', so don't get confused if you see it in older skins).

> **AMENDMENT 2:** [Darksky.net](https://blog.darksky.net/), home of the Dark Sky API weather service, first announced that their API would shut down at the end of 2021, but that was later updated to March 31st, 2023. It has now officially been closed. 

> **AMENDMENT 3:** Yahoo Weather seems to have changed some coding on their end that has broken the regexp used in some skins. Thanks to xenium, you can find the latest fix for the ever popular [Mond](https://www.deviantart.com/apexxx-sensei/art/Mond-762455575) skin [here](https://forum.rainmeter.net/viewtopic.php?p=211625&hilit=mond#p211639), which you should also be able to use to correct other skins as needed. Please remember though that this fix will only work so long as Yahoo does not change anything else in the future and, if and/or when that does happens, there is no guarantee another fix will be provided. 


### ‣ Why does this visualizer prevent my computer from sleeping?
> Visualizers work because of a plugin called [AudioLevel](https://docs.rainmeter.net/manual/plugins/audiolevel/) which continuously monitors your entire system for audio (how it does this is explain in the docs; and, no, it is not possible to make it program specific). Due to that plugin, it's not possible to have a visualizer loaded and also have a system go to sleep. 

> In order to allow your system to sleep, the only options available are to either not use a visualizer or to set up a way to have the visualizer be unloaded when it's not "in use" (this is generally done when music is not being played). The !ActivateConfig/!DeactivateConfig and/or the !ToggleConfig [bangs](https://docs.rainmeter.net/manual/bangs/#Skin) can be used for this (important note: the !Show/!Hide bangs are not the same thing - the skin remains loaded, they just determine if you can see it or not). User eclectic-tech has shared a simple method for achieving this via a utility skin [here](https://forum.rainmeter.net/viewtopic.php?t=28183#p146657), but it's important to remember that, along with updating the code to suit your needs, you will also need to keep this skin loaded in order for it to work. 


### ‣ How do I put a visualizer behind part of the wallpaper?
> To create a layered or 3D effect, you simply need to cut out the part of the wallpaper you want the visualizer to go behind (using whatever image editing software you prefer), make that into an image skin (see 'Basic Example Code' below), and then use [LoadOrder](https://docs.rainmeter.net/manual/settings/skin-sections/#LoadOrder) to create the effect. You can find a video tutorial [here](https://www.youtube.com/watch?v=g4IjPDMWezg).

> As with all skins, it's important to remember that you must leave room for your taskbar or you risk it going behind the skin and becoming unusable (note: setting the skin to 'On Desktop' has **no affect** on this as it is not something rainmeter can control). Also, if you have an trouble with your image layer not sizing correctly, please check [this post](https://www.reddit.com/r/Rainmeter/comments/4ksjxr/solutions_to_the_layered_3d_background_not_sizing/) for possible fixes. 

> Basic Example Code:

>     [Rainmeter]
>     Update=-1
>     
>     [Cutout]
>     Meter=Image
>     ImageName=(whatever the image is named plus the file type)
>     W=(whatever the width is)
>     H=(whatever the height is)

> **AMENDMENT:** JaxOriginals' [Modular Visualizer](https://www.deviantart.com/jaxoriginals/art/ModularVisualizer-Visualizer-of-your-own-903806619Overlay) does have a 'module' (as they call it) to produce layering effects; however, Jax's skins work more as an entire system in their own right via a centralized hub skin ([JaxCore](https://www.deviantart.com/jaxoriginals/art/JaxCore-v5-Celebrating-it-s-1-Year-Anniversary-921052858)) and all the parts of that system make use of multiple various [addons](https://github.com/Novadestin/rainrepo/wiki/%23-RainRepo-wiki:-Terminology.#what-is-an-addon) to achieve the functionality it has beyond what rainmeter alone can do. As such, while not trying to discourage people from using it (quite the opposite, Jax makes great skins), it is our policy to make sure people are aware of the use of such addons so that they can better understand what's happening and manage their own systems as they see fit. 


### ‣ How do I put a visualizer behind part of a “live” (aka animated) background?
> While working with static images is relatively easy (and explained in the question above), the short answer to this question is you can't and the long answer is it's damn near impossible unless you're highly specific on what wallpaper is used and what you're trying to accomplish with it. 

> The reason for that is because rainmeter has no way of communicating with any of the programs that would be displaying the live wallpaper and rainmeter itself can't do video in any fashion, so the only option would be to turn the part of the animated wallpaper you want layered above into a [gif](https://docs.rainmeter.net/tips/animated-gif-files/). But, while that might seem like a straight forward enough option, it presents multiple problems, such as: gifs already using a greater amount of resources and the larger they are the more they’ll use; full screen skins are a big no-no in rainmeter as they interfere with windows elements like the taskbar; there’s no way to match the speed/timing/etc of the wallpaper so things will appear out of sync; any effects covering the whole wallpaper/that are randomized/that follow the mouse/etc cannot be replicated; the editing software you use to record the wallpaper and/or make the gif may change the color or something thus changing how it looks against the wallpaper; etc. 

> On top of all that, most of the time when people ask about this, their eyes are too big for their stomach as it were and they ask about wallpapers that would never work in the first place. Take [this one](https://steamcommunity.com/sharedfiles/filedetails/?id=2478886780) as an example. That's not just a video on a loop; the petals are “interactive” and there's a day/night cycle, both of which would be impossible to replicate. So, even though it might seem simple enough to just record your desktop and make a gif out of the tiny section you want the visualizer behind, it’s really an impossible task to get right and make "seamless". A wallpaper [like this one](https://steamcommunity.com/sharedfiles/filedetails/?id=2225489099) is probably the best you can try with, but in turning it into a gif, it begs the question of why you’d need the animated wallpaper anymore once you’ve removed the need for the animated piece of it. 

> End of the day, you can try if (and only if) you are very selective about what you’re using and what you’re aiming for, but overall it is not recommended or even possible in the vast majority of cases. It's simply nothing even remotely close to what rainmeter's designed for and, as far as I know, the developers have no intention of changing that.
