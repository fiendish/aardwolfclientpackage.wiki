## It looks like MUSHclient is a Windows app. Is there a version for Mac or Linux?
The state of computers today is that Windows has had market dominance for so long that a lot of very smart people have spent a lot of time making it so that Windows apps can be run on Mac (though only on Intel CPU Macs) and Linux operating systems. Two primary methods are explained below -- running through [[Wine|Mac-and-Linux#running-mushclient-in-wine]] and running inside a [[virtual machine|Mac-and-Linux#running-mushclient-in-a-virtual-machine]].

I (Fiendish) run the Aardwolf MUSHclient Package on both Linux and Mac OS (Intel). So yes, it is indeed possible to run this on all three major platforms. And it's pretty easy with a few small caveats that will be explained.

## Running MUSHclient in Wine
### What is Wine?
[WineHQ](http://www.winehq.org) describes it in the following basic way: "Wine lets you run Windows software on other operating systems. With Wine, you can install and run these applications just like you would in Windows."

You can also see the [Wikipedia entry for Wine_(software)](https://secure.wikimedia.org/wikipedia/en/wiki/Wine_(software)) to learn more.

One of the major benefits of using Wine is that you do not need to install Windows.

### How do I install Wine in Linux?

Installing Wine in Linux is as simple and straightforward as installing anything else from the command line. Just open up a terminal and, for example...

In Ubuntu you could type:

    sudo apt-get install wine

In Fedora you could type:

    sudo yum install wine

In Gentoo you could type:

    sudo emerge wine

And so on...

### How do I install Wine on a Mac?
Requirements:
 * A Mac with an x86 CPU (All Macs made since 2007 use x86 CPUs). Older PPC or ancient 68k Macs cannot use Wine.
 * (maybe) X11 (this is already installed by default on Snow Leopard and Leopard. If you are running Tiger, you can install X11 from your Tiger installation DVD using the "Optional Installs.mpkg" file. This may also be automatically installed for you by other packages.)

Either <http://winebottler.kronenberg.org/> or <http://www.playonmac.com/> or <http://wineskin.urgesoftware.com/> are really good options for getting Wine running on your Mac.

## Running MUSHclient in a virtual machine

### What is a virtual machine?
Unlike Wine, where you do not need to actually install Windows to use Windows software, setting up a virtual machine means essentially creating a whole virtual computer running a second operating system that runs inside of your main operating system. Popular virtual machine software for the Mac includes [VirtualBox](http://www.virtualbox.org/), [VMware Fusion](http://www.vmware.com/products/fusion/overview.html), [Parallels Desktop](http://www.parallels.com/products/desktop/). Of those three, [VirtualBox](http://www.virtualbox.org/) has the significant benefit that it doesn't cost anything because it is [free/open source software](https://secure.wikimedia.org/wikipedia/en/wiki/Free_software).

### How do I install a virtual machine on a Mac?
Requirements:
 * A Mac with an x86 CPU (All Macs since 2007 have x86 CPUs). Older PPC or ancient 68k Macs cannot run modern virtual machine software.

After installing your virtual machine host software, you will need to install Windows as a guest operating system. Whichever software you choose will walk you through this process. After installing Windows inside your virtual machine, you will have a fully functional secondary operating system inside of which you can then download and run the Aardwolf MUSHclient Package.