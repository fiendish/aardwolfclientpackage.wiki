## (aard_package_update_checker.xml)

This plugin enables the Aardwolf MUSHclient Package, if you choose, to automatically check for new beta versions from this google code repository every time you launch MUSHclient.

## Enabling update checks

The very first time you launch a new copy of the Aardwolf MUSHclient Package you should see this message:

[[images/update_check_first_run.png]]

Choosing `[Yes]` will enable update checks. Choosing `[No]` will not.

At any time during play you can change your mind as indicated in the message by simple installing or removing the Aardwolf_Package_Update_Checker plugin (aard_package_update_checker.xml).

## Can I make the update check run more often than once per startup?

The plugin has the following built-in command for that:
```
package update check
```

## How do I know when there is a new version available?

If the update checker plugin finds a new update, you will see a message pop up like this one:

[[images/update_check_updates.png]]

### What happens if I choose `[Ok, Get It]`?

That will launch your default web browser to this URL which will always download the newest development release:

https://github.com/fiendish/aardwolfclientpackage/archive/MUSHclient.zip

### What happens if I choose `[Ignore]` or press Esc or just close the message dialog?

If you choose to ignore the update message, you will not be informed about updates again until another version is released. As a reminder of this policy, you will be shown a message similar to this one:

[[images/update_check_ignore.png]]

## How does it know what version I have?

It uses the `AardwolfPackageChanges.txt` file in your MUSHclient directory. Please never modify this file.