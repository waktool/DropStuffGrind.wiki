# Drop Stuff & Grind
A Pet Simulator 99 macro for Windows.

## Functionality
This macro hatches drops stuff in the last zone, grinds it, and completes related tasks:
- Drops items in the last zone.
- Eats fruit as often as you want.
- Claims free gifts.
- Drops flags in the last zone.
- Drop sprinklers in the last zone.
- Uses your ultimate in the last zone.
- Auto-reconnects.

# Installation

## AutoHotKey
Download AutoHotKey 2.0 from https://www.autohotkey.com/ and install it.

## Macro
1. Download the macro's zip file.
2. Unzip the downloaded file.
3. Remove the zip file after extraction.

# Requirements

## Computer Settings

| Setting | Requirement | How To Change |
| --- | --- | --- |
| Display Resolution | 1920x1080 | <kbd>Windows</kbd>+<kbd>I</kbd> > `Home` > `Display` |
| Scale | 100% | <kbd>Windows</kbd>+<kbd>I</kbd> > `Home` > `Display` |
| Keyboard | QWERTY | <kbd>Windows</kbd>+<kbd>I</kbd> > `Time & language` > `Language & region` |
| Language | English | <kbd>Windows</kbd>+<kbd>I</kbd> > `Time & language` > `Language & region` |

## Roblox Settings

| Setting | Requirement | How To Change |
| --- | --- | --- |
| Roblox Version | Web (not Microsoft Store) | https://www.roblox.com/ |
| Camera Mode | Classic | <kbd>Escape</kbd> > `Settings` |
| Movement Mode | Default | <kbd>Escape</kbd> > `Settings` |
| Action Mode | Priority | `Settings icon` > `Action Menu` |
| Vibrations | Off | `Settings icon` > `Action Menu` |

## Pet Simulator 99

Ensure all worlds and zones are unlocked.

### Items Required
The following are recommended for the macro.
- Lots of an item to drop (e.g., Party Box)

### Items Recommended
The following are recommended for the macro.
- Auto Farm Gamepass
- Super Magnet Enchant

# Using the Macro

## Loading the Macro
1. Navigate to the folder where you extracted the zip file.
2. Double-click the `ahk` file. This will initiate the macro and display the user interface.

## Regular Use
1. Load Pet Simulator 99.
2. Navigate to the last world.
3. Run the macro.

> [!NOTE]  
> Do not rotate the camera. It can be zoomed in and out but any rotation will cause any movement to certain areas to fail.

# Hot Keys
| Key | Function |
| --- | --- |
| <kbd>F5</kbd> | Exit the macro. |
| <kbd>F8</kbd> | Pause the macro. |

> [!NOTE]  
>  These shortcuts are configurable in the `Settings.ini` file.

# User Interface

| Control | Type | Description |
| --- | --- | --- |
| Pause | Button | Pauses the macro |
| Wiki | Button | Opens this wiki |

# User Configuration

## Basic Configuration
Basic configuration is completed in the `Settings.ini` file. Any changes made to this file take effect immediately.

## Advanced Configuration
Advanced configuration is completed using the following `ahk` files. The macro must be restarted for any of these changes to take effect.
| File | Description |
| --- | --- |
| `Lib\Movement.ahk` | Contains paths to different areas (e.g., VIP, best egg). |
| `Lib\Coords.ahk` | Contains coordinate locations for PS99 controls. |
| `Lib\Delays.ahk` | Contains delay times between different in-game actions (e.g., after closing the Inventory menu). |