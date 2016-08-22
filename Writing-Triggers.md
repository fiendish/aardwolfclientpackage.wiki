Scripting is a complicated subject that has been addressed by documentation for MUSHclient itself. See the following pages for some help on writing triggers:

  * [MUSHclient documentation: triggers](http://www.mushclient.com/scripts/doc.php?general=triggers)
  * [Introduction to scripting](http://www.mushclient.com/forum/?id=6030)
  * [Making a simple trigger](http://www.mushclient.com/forum/?id=8086)
  * [Making a script to count mobs killed](http://www.mushclient.com/forum/?id=8411)
  * [Video showing how to make a trigger](http://www.mushclient.com/forum/?id=9626)
  * [Scripting function list](http://www.mushclient.com/scripts/doc.php?general=function_list)
  * [Complete online documentation for MUSHclient](http://www.mushclient.com/scripts/doc.php)

## I tried making a trigger but it isn't firing. What did I do wrong?

In zMUD, if you make a pattern that looks like

    This is a pattern

It will match on 

    HELLO This is a pattern FROM THE FUTURE!!!

Because zMUD's standard pattern format is sloppy and begins and ends with implicit `"*"`.

MUSHclient works differently. MUSHclient's standard pattern format treats your pattern as if it begins with `"^"` and ends with `"$"`. There is no implicit allowance for extra garbage outside of the pattern. In MUSHclient if you want to catch

    HELLO This is a pattern FROM THE FUTURE

and also just

    This is a pattern

Then you would need to make your pattern something like

    *This is a pattern*

Or switch to using [regular expressions](http://mushclient.com/scripts/doc.php?general=regexp), which are much more expressive (but are trickier to get right).

## How do I make multi-state triggers?

See this forum post explaining how to translate the zMUD/CMUD multi-state trigger concept into MUSHclient triggers:

<http://www.mushclient.com/forum/bbshowpost.php?bbsubject_id=10338>

## zMUD lets me add triggers from the input bar. How do I do that in MUSHclient?

See the guide page on that subject here:
[[Command Line Aliases And Triggers]]

## How do I trigger on new GMCP data?

The short answer is that you can't, but you can do something else.

First a 2 minute lesson on GMCP in MUSHclient (If you don't care to understand how GMCP works, skip down to the section [GMCP How-To](#gmcp-how-to)):

GMCP is just a special case of what are called "[subnegotiations](https://tools.ietf.org/html/rfc854)" in the Telnet data stream. Any time the server sends you `[0xFF 0xFA]` (IAC SB) and then some special number and then some data and then `[0xFF 0xF0]` (IAC SE), that is called a subnegotiation and the data is treated differently. One major difference is that the data is not shown in your main output text by default. GMCP is just what we call it when the server uses 201 for the special number and then formats the embedded data using the JSON data transmission format. MUSHclient enables receipt and handling for subnegotiations, but it still does not natively understand the GMCP number or JSON formatting without help from the [[GMCP Handler|GMCP-Handler]] plugin which is an interpreter plugin provided here. 

(If, after reading the rest of this, you strongly dislike this approach, you can petition for native GMCP protocol trigger support on the MUSHclient forums at <http://mushclient.com/forum/>)

(For a more detailed technical discussion of GMCP, see <http://mushclient.com/gmcp>)

All "subnegotiation" messages in MUSHclient get consumed by the GMCP Handler plugin, which analyzes them for GMCP content and then announces to other plugins that it got a new GMCP message and which message it got. It doesn't announce the message contents, just which message arrived. You can then later inspect the latest received values for that message type.

When a char.status comes through, for example, it says "Hey everyone I got a new char.status". It does this using the BroadcastPlugin function.

#### GMCP How-To
In any plugin that wants to know when GMCP data has arrived, you can add a function called OnPluginBroadcast that will get called automatically any time another plugin does BroadcastPlugin. See <http://www.gammon.com.au/scripts/doc.php?function=BroadcastPlugin> for more details on that. In this case you would want your plugin's OnPluginBroadcast function to specifically look for messages from the GMCP handler.

A typical OnPluginBroadcast for GMCP messages might look like this...
```lua
function OnPluginBroadcast(msg, id, name, text)
  if id == "3e7dedbe37e44942dd46d264" then -- message from the gmcp handler
    if (text == "char.status") then
       -- these next 3 lines fetch the char.status table and put it into a variable called charstatus
       res, gmcparg = CallPlugin("3e7dedbe37e44942dd46d264","gmcpval","char.status")
       luastmt = "charstatus = " .. gmcparg
       assert (loadstring (luastmt or "")) ()

       mylevel = tonumber(charstatus.level)
       myState = tonumber(charstatus.state)
    end
  end
end
```
If you want, you can [grab the latest version of gmcphelper from this repository](https://raw.githubusercontent.com/fiendish/aardwolfclientpackage/development/MUSHclient/lua/gmcphelper.lua) which has a nice little function that helps simplify and clean that up. It goes in the MUSHclient\lua directory.

With this addition, you can get the same result with:
```lua
require "gmcphelper"
function OnPluginBroadcast(msg, id, name, text)
  if id == "3e7dedbe37e44942dd46d264" then -- message from the gmcp handler
    if (text == "char.status") then
       mylevel = tonumber(gmcp("char.status.level"))
       myState = tonumber(gmcp("char.status.state"))
    end
  end
end
```
Or you could choose to still grab the whole char.status table all at once with:
```lua
require "gmcphelper"
function OnPluginBroadcast(msg, id, name, text)
  if id == "3e7dedbe37e44942dd46d264" then -- message from the gmcp handler
    if (text == "char.status") then
       charstatus = gmcp("char.status")
       mylevel = tonumber(charstatus.level)
       myState = tonumber(charstatus.state)
    end
  end
end
```
Notes:

If you use the linked file for the gmcp() function, it will return nil if you haven't received that data from the MUD yet.
 
You do not need to be working in a plugin to use the gmcp() function added by `require "gmcphelper"`, but only a plugin can have an OnPluginBroadcast function that is automatically notified when new GMCP data arrives.