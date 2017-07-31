# Frequently Asked Questions

**Isn't this just Bobs UI?**  

Well yes, sorta. It's BobsUI + several years? of fixes and patches needed to keep it working. The last official release of BobsUI was for patch version 1.117 (We are now on 1.123). BobsUI hasn't been updated in ages and every time Broadsword makes a change people in the community have been responsible for patching their UIs. This typically means someone fixes it and posts a zip on PostCount or in Discord and everyone just copies those files over. This has been going on for a long time and from a fresh install of DAOC BobsUI was actually kinda a pain to to get setup and working properly. You had to hunt down and install several patches to get it working. My goal here was to just have something that worked in a centralized place that everyone could easily find and access.

**Why did you choose to do this now?**  

With the latest update Broadsword introduced a new currency in game and basically broke 80+ styles in BobsUI. (the pperdoll.bmp files). I manually updated all 80+ of these image files to work (Thanks to my great MS paint skillz) and decided distributing them individually via some zip / patch was too much.

**I don't want to re-download all of this, how can I make my UI work?**  

Since this is github you can navigate and download any file you need. Just search for it in the source tree and replace you local copy with whatever you needed. 

**Where can I find the pperdoll.bmp file?**  

There are 87 of them! They are all located somewhere under "custom\Options\Dialog Skin\Style". Each possible style for BobsUI has an entry here and within each style there may be sub-entries (for color variants of that style). Find the pperdoll.bmp images under the "OldStyle" directory within.  

**The Large (512) NF maps look BAD!**  
Thats not a question, but I know! I don't have good sources for the NF maps. To make the 512x512 maps work I had to resize the 256x256 ones. They are basically just stretched. If someone has better quality NF maps that are actually up to date let me know and I'll include them (looking at you Broadsword) 

**The OptionsChooser crashes when I select something, why?**  
Make sure you copy the "custom" directory you downloaded to your DAOC UI directory **BEFORE** running the options chooser.

**Where is the UI directory?**  
It is a sub-directory of where you installed the game. Typically this means C:\Program Files (x86)\Electronic Arts\Dark Age of Camelot\ui

**XXX Doesn't Work!**  
I'm unable to test all the possible combinations of options in this UI. If you find something that doesn't work let me know and I'll try to fix it. You can open an issue here on github (preferred) or post on PostCount (@Ewer) or find me in Discord  (@Ewer) in the Ywain discord. 

**Why did you change the name / rebrand this?**  
I'm not trying to take credit for all of Bobs hard work. I just wanted everything to point back to this (github) as much as  possible to avoid any confusion and to make sure people got the right thing.