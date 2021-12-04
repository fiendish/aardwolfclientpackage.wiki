## It looks like MUSHclient is a Windows application. Is there a version for Mac or Linux?
The state of computers today is that Windows has had market dominance for so long that a lot of very smart people have spent a lot of time making it so that Windows apps can be run on Mac (though only on Intel CPU Macs) and Linux operating systems. Two primary methods are explained below -- running through [[Running MUSHclient in Wine|Mac-and-Linux#running-mushclient-in-wine]] and running inside a [[Running MUSHclient in a virtual machine|Mac-and-Linux#running-mushclient-in-a-virtual-machine]].

I (Fiendish) run the Aardwolf MUSHclient Package on both Linux and Mac OS (Intel). So yes, it is indeed possible to run this on all three major platforms. And it's pretty easy with a few small caveats that will be explained.

## Running MUSHclient in Wine
### What is Wine?
[WineHQ](http://www.winehq.org) describes it in the following basic way: "Wine lets you run Windows software on other operating systems. With Wine, you can install and run these applications just like you would in Windows."

One of the major benefits of using Wine is that you do not need to install Windows.

### How do I install Wine?

Requirements:
 * A Mac or GNU/Linux PC with an x86 or ARM CPU from the last few decades (Macs from before 2007 cannot use Wine).

If you have macOS 10.8-10.14 visit https://dl.winehq.org/wine-builds/macosx/download.html (I prefer the "Staging" version)

If you have macOS 10.15 or later:
* visit https://www.playonmac.com/en/ (free)
* or visit https://www.codeweavers.com/products/crossover-mac (commercial)
* or install it with homebrew (https://brew.sh) with the command `brew install --cask --no-quarantine gcenx/wine/wine-crossover` (from https://github.com/Gcenx/homebrew-wine) and then run `wine MUSHclient.exe` from your terminal.

If you're running a GNU/Linux distribution, visit https://wiki.winehq.org/Download (I prefer the "Staging" version)

## Running MUSHclient in a virtual machine

### What is a virtual machine?

Unlike Wine, where you do not need to actually install Windows to use Windows software, setting up a virtual machine means essentially creating a whole virtual computer running a second operating system that runs inside of your main operating system. Popular virtual machine software for the Mac includes [VirtualBox](http://www.virtualbox.org/), [VMware Fusion](http://www.vmware.com/products/fusion/overview.html), [Parallels Desktop](http://www.parallels.com/products/desktop/). Of those three, [VirtualBox](http://www.virtualbox.org/) has the significant benefit that it is [free/open source software](https://secure.wikimedia.org/wikipedia/en/wiki/Free_software) and doesn't cost anything.

### How do I install a virtual machine?
Requirements:
 * A Mac or GNU/Linux PC with an x86 CPU from the last few decades (Macs from before 2007 cannot use Wine).

After installing your virtual machine host software, you will need to install Windows as a guest operating system. Whichever software you choose will walk you through this process. After installing Windows inside your virtual machine, you will have a fully functional secondary operating system inside of which you can then download and run the Aardwolf MUSHclient Package.