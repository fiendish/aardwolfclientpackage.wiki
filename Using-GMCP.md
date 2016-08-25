First a 2 minute lesson on GMCP in MUSHclient (If you don't care to understand how GMCP works, skip down to the section [GMCP How-To](#gmcp-how-to)):

GMCP is just a special case of what are called "[subnegotiations](https://tools.ietf.org/html/rfc854)" in the Telnet data stream. Any time the server sends you the bytes `[0xFF 0xFA]`<sup name="iacsbiacse">[1](#f1)</sup> and then some special number and then some data and then the bytes `[0xFF 0xF0]`<sup name="iacsbiacse">[1](#f1)</sup>, that is called a subnegotiation and the data is treated differently. Probably the biggest difference is that the data is not shown in your main output text. GMCP is just what we call it when the server uses 201 for the special number and then formats the embedded data using the [JSON](http://json.org) data transmission format. 

<sup name="f1">1</sup> We call these bytes `IAC SB` and `IAC SE`, or `Interpret As Command - Subnegotiation Begin` and `Interpret As Command - Subnegotiation End` [↩](#iacsbiacse)

MUSHclient enables us to write plugins to handle arbitrary subnegotiations, but it does not natively understand the GMCP number or JSON formatting. To add that functionality we have the [[GMCP Handler|GMCP-Handler]] plugin, which is provided with the Aardwolf MUSHclient Package. One of the results of this is that you cannot add a "Trigger" for GMCP data. You can access existing information from anywhere using the methods shown below, but you can only get notified of new data via plugin broadcasts which are only available in plugins.

(If, after reading the rest of this, you strongly dislike the described approach, you can always petition for native GMCP trigger support on the MUSHclient forums at <http://mushclient.com/forum/>)

(For a more detailed technical discussion of GMCP, see <http://mushclient.com/gmcp>)

All "subnegotiation" messages in MUSHclient get read by the GMCP Handler plugin, which analyzes them for GMCP content and then announces to other plugins that it got a new GMCP message and which message it got. It doesn't announce the message contents, just which message arrived. You can then later inspect the latest received values for that message type.

When a char.status comes through, for example, it says "Hey everyone I got a new char.status". Then any script that is interested can request char.status values after that.

# GMCP How-To
There are two ways to interact with GMCP.

1. [Ask the GMCP Handler plugin for existing data.](#asking-for-existing-gmcp-data) This can be done from anywhere.
2. [Get notified when new GMCP data has arrived.](#getting-notified-when-new-gmcp-data-arrives) This can only be done inside plugins because of the aforementioned technical limitation in MUSHclient's ability to natively handle GMCP.

### Asking for existing GMCP data
All GMCP data is managed for you by the GMCP Handler plugin. To look at any of the values, you ask the handler for them using [CallPlugin](http://mushclient.com/scripts/doc.php?function=CallPlugin) with the handler plugin ID. Tables of values are returned as text representations of the actual data that must be converted back into Lua tables on your end. Note: You do not need to be working in a plugin to access GMCP data. You can do this in any of your triggers or aliases.
```lua
-- these next 3 lines fetch the char.status table as text and convert it to a Lua table called charstatus
res, gmcptext = CallPlugin("3e7dedbe37e44942dd46d264","gmcpval","char.status") -- The GMCP Handler's plugin ID is 3e7dedbe37e44942dd46d264
luastmt = "charstatus = " .. gmcptext
assert (loadstring (luastmt or "")) ()

-- these two lines then access your current player state and level
myState = tonumber(charstatus.state)
myLevel = tonumber(charstatus.level)
```
If you want, you can [grab the latest version of gmcphelper from this repository](https://raw.githubusercontent.com/fiendish/aardwolfclientpackage/development/MUSHclient/lua/gmcphelper.lua) which has a nice little function that helps simplify and clean that up. It goes in the MUSHclient\lua directory.

With this addition, you can get the same result with:
```lua
require "gmcphelper" -- adds the gmcp() function for simplifying data access
charstatus = gmcp("char.status") -- fetch char.status and return it as a Lua table
myState = tonumber(charstatus.state)
myLevel = tonumber(charstatus.level)
```
You could also fetch individual values directly like:
```lua
require "gmcphelper" -- adds the gmcp() function for simplifying data access
myState = tonumber(gmcp("char.status.state"))
myLevel = tonumber(gmcp("char.status.level"))
```

### Getting notified when new GMCP data arrives
The GMCP handler plugin notifies other plugins of new data using the [BroadcastPlugin](http://mushclient.com/scripts/doc.php?function=BroadcastPlugin) function which runs the (optional) [OnPluginBroadcast](http://mushclient.com/scripts/doc.php?general=plugin_callbacks) functions in all other plugins. In any plugin that wants to know when GMCP data has arrived, you can thus add `function OnPluginBroadcast(msg, id, name, text) ... end` that will get called automatically any time another plugin uses BroadcastPlugin. To do something on new GMCP data, you can look specifically for messages from the GMCP handler as described below.

A typical OnPluginBroadcast for GMCP messages using the gmcp() function given above might look like this...
```lua
require "gmcphelper" -- adds the gmcp() function for simplifying data access
function OnPluginBroadcast(msg, id, name, text)
  if id == "3e7dedbe37e44942dd46d264" then -- message from the GMCP Handler
    if (text == "char.status") then -- the GMCP Handler plugin says "I got a new char.status!"
       charstatus = gmcp("char.status")
       myLevel = tonumber(charstatus.level)
       myState = tonumber(charstatus.state)
    end
  end
end
```

Putting that into a basic plugin might look like this:
```lua
<?xml version="1.0" encoding="iso-8859-1"?>
<!DOCTYPE muclient>
<muclient>
<plugin
   name="TestReceiveGMCP"
   author="Fiendish"
   id="187e186c839d447cf932493e"
   language="Lua"
   purpose="Tests receiving new GMCP in the OnPluginBroadcast callback."
   date_written="2016-08-25 17:26:00"
   requires="4.70"
   version="1.0"
   >
</plugin>
<script>
<![CDATA[
require "gmcphelper" -- adds the gmcp() function for simplifying data access
function OnPluginBroadcast(msg, id, name, text)
  if id == "3e7dedbe37e44942dd46d264" then -- message from the GMCP Handler
    print("Received announcement of new GMCP: "..text)
    if (text == "char.status") then
       charstatus = gmcp("char.status")
       myLevel = tonumber(charstatus.level)
       myState = tonumber(charstatus.state)
       print("myLevel", myLevel, "myState", myState)
    end
  end
end

function OnPluginInstall()
   print("You've installed the GMCP test plugin.")
end
]]>
</script>
</muclient>
```