There is a new subsystem being developed that allows plugin authors to unify the look of their miniwindows with an overall color theme.

## Switching Themes ##
Type `aard theme change` and then select the theme you want to use.

[[images/theme_chooser.png|alt=Screenshot of the color theme chooser dialog]]

## Making Your Own Themes ##
Inside the `MUSHclient/lua/mw_themes` directory, you should find some Lua files. Inside each file is the definition for one color theme. You can make your own theme by copying the contents of one of the stock theme files such as Charcoal.lua (shown below) into a new file. 

If you make a good theme, be sure to send it to Fiendish in game! If he likes it, he'll include it in the package to distribute to everyone.

The name of your file will be the name of the theme, but with any underscores converted into spaces. The theme switcher will automatically detect any Lua files inside that directory. Make sure to use your own unique theme names to avoid having them accidentally overwritten in an update.

Charcoal.lua:
```Lua
-- Copy this file to create your own custom themes, but please do not modify this file.

-- CHARCOAL THEME
return {
   LOGO_OPACITY = 0.05,

   PRIMARY_BODY = 0x000000,
   SECONDARY_BODY = 0x333333,
   BODY_TEXT = 0xc8c8c8,

   -- flat buttons
   CLICKABLE = 0x444444,
   CLICKABLE_HOVER = 0x151515,
   CLICKABLE_HOT = 0x303050,
   CLICKABLE_TEXT = 0xc8c8c8,
   CLICKABLE_HOVER_TEXT = 0xdddddd,
   CLICKABLE_HOT_TEXT = 0xcfc5df,

   TITLE_PADDING = 2,

   -- for 3D surfaces
   THREE_D_HIGHLIGHT = 0x909090,

   THREE_D_GRADIENT = false,
   THREE_D_GRADIENT_ONLY_IN_TITLE = true,
   THREE_D_GRADIENT_FIRST = 0x555555,
   THREE_D_GRADIENT_SECOND = 0x555555,

   THREE_D_SOFTSHADOW = 0x222222,
   THREE_D_HARDSHADOW = 0x000000,
   THREE_D_SURFACE_DETAIL = 0xc8c8c8, -- for contrasting details/text drawn on 3D surfaces

   -- for scrollbar background
   SCROLL_TRACK_COLOR1 = 0x444444,
   SCROLL_TRACK_COLOR2 = 0x696969,
   VERTICAL_TRACK_BRUSH = miniwin.brush_hatch_forwards_diagonal,

   DYNAMIC_BUTTON_PADDING = 20,
   RESIZER_SIZE = 16
}
```

## Theme Examples ##

<a href="images/theme_fourpanel.png">
[[images/theme_fourpanel.png|alt=Screenshots of different color themes side-by-side]]
</a>

## How To Themeify Your Miniwindows ##

Making your existing un-themed miniwindows work with the theme system requires following just a few steps and guidelines.

* At the very top of the script section of your plugin, add `require "mw_theme_base"`. This will create a namespace called `Theme`, which will contain all of the special theme colors and functions (e.g. `Theme.BODY_TEXT` etc).
* For window borders, title bars, resize widgets, and 3D boxes, always use the included special functions (described below).
* As much as possible, stick to using the named colors shown above for your other interface elements like lines, buttons, and standard text. If you aren't sure which color to use for a certain element, try to coordinate with the nearest match in the stock package miniwindows like the communication log. If you don't think that any of the named colors are right for what you want to do, contact Fiendish about adding new named colors.
* (in progress)