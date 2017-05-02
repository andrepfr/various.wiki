I use Caps Lock to switch between US standard and my personal US umlaut layout.

1. We need to deactivate the standard function of Caps Lock:
```
sudo apt-get install gnome-tweak-tool
```
2. Go to "Typing" -> "Caps Lock key behavior" -> "Caps Lock is disabled"
3. Copy the following file to `/usr/share/X11/xkb/symbols`:
```
/////////////////////////////////////////////////////////////////////////////////
//
// Generated keyboard layout file with the Keyboard Layout Editor.
// For more about the software, see http://code.google.com/p/keyboardlayouteditor
//

default partial alphanumeric_keys
xkb_symbols "ap"
{
	name[Group1] = "English (US, Umlauts)";
	include "us(basic)"
	key <AC10> { [     odiaeresis,     Odiaeresis                                 ] }; // ö Ö 
	key <AC11> { [     adiaeresis,     Adiaeresis                                 ] }; // ä Ä 
	key <AD11> { [     udiaeresis,     Udiaeresis                                 ] }; // ü  
	
	include "level3(ralt_switch)"
};

```
4. Now we just need to configure Ubuntu to switch the keyboard layout by pressing Caps Lock.
System Settings -> Keyboard -> Shortccuts -> Typing -> Switch to next source -> Now press the "Caps Lock" key.