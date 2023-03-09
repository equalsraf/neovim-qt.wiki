# Neovim Qt Configuration Options
>This page describes all of the configuration options supported by NeovimQt.  
>Scroll down to see the list of options available, along with images and examples.  
## [QSettings](https://doc.qt.io/qt-5/qsettings.html) config
### Location
* For linux/mac
```
~/.config/nvim-qt/nvim-qt.conf
```
* For Windows\
Windows QSettings is in Windows registry
```
HKEY_CURRENT_USER\Software\nvim-qt\nvim-qt
```
### Possible options
* ext_tabline
* ext_popupmenu
* ext_linegrid
## Common Configuration Options:
 - **[guicursor](#guicursor)** - Modifies cursor visuals and color.  
 - **[guifontwide](#guifontwide)** - Provide a font for CJK and other wide characters.  
 - **[GuiFont](#GuiFont)** - Set the Neovim shell font.  
 - **[GuiLinespace](#GuiLinespace)** - Adds additional space between rows.  
 - **[GuiPopupmenu](#GuiPopupmenu)** - Enable/Disable the GUI popupmenu.
 - **[GuiRenderLigatures](#GuiRenderLigatures)** - Enable/Disable font ligature support.  
 - **[GuiScrollBar](#GuiScrollBar)** - Enable/Disable the GUI scrollbar.  
 - **[GuiTabline](#GuiTabline)** - Enable/Disable the GUI tab interface.  
 - **[GuiWindowOpacity](#GuiWindowOpacity)** - Set window transparency.  
 - **[GuiAdaptiveStyleList](#GuiAdaptiveStyleList)** - 
 - **[GuiClipboard](#guiclipboard)** - Experimental support for clipboard provider. 
 - **[GuiDrop](#GuiDrop)** - 
 - **[GuiForeground](#GuiForeground)** - 
 - **[GuiLoaded](#GuiLoaded)** - 
 - **[GuiMousehide](#GuiMousehide)** - 
 - **[GuiShowContextMenu](#GuiShowContextMenu)** - 
 - **[GuiTreeviewHide](#GuiTreeviewHide)** - 
 - **[GuiTreeviewShow](#GuiTreeviewShow)** - 
 - **[GuiTreeviewToggle](#GuiTreeviewToggle)** - 
 - **[GuiWindowFullScreen](#GuiWindowFullScreen)** - 
 - **[GuiWindowMaximized](#GuiWindowMaximized)** - 

## Generic Vim Options
These options can be set anywhere, and do not require the Neovim Qt runtime. You can set these options from `init.vim`.

### guicursor
### guifont
### guifontwide
### linespace

## NeovimQt Specific Options
These options are specific to Neovim Qt. The options cannot be set from `init.vim`, they must be set
from `ginit.vim`.  

These options require the Neovim Qt Runtime.  

You can experiment with these options in the commandline of any NeovimQt session.  

### GuiAdaptiveColor
Adjusts the GUI to use the Neovim `colorscheme`.  

Adaptive color does not work on all platforms and widget styles.  

If you experience issues, try `:GuiAdaptiveStyle Fusion`.  

`:GuiAdaptiveColor 0` (Default):  
![GuiAdaptiveColor 0](https://user-images.githubusercontent.com/11207308/108419665-d3911800-7200-11eb-86c1-c540cd6a5fd4.png)

`:GuiAdaptiveColor 1`:  
![GuiAdaptiveColor 1](https://user-images.githubusercontent.com/11207308/108419702-dee44380-7200-11eb-9376-41ac3391167a.png)

### GuiAdaptiveFont
Adjusts the GUI to use the same font as the Neovim shell font.  

Adaptive color does not work on all platforms and widget styles.  

If you experience issues, try `:GuiAdaptiveStyle Fusion`.  

`:GuiAdaptiveFont 0` (Default):  
![GuiAdaptiveFont 0](https://user-images.githubusercontent.com/11207308/108421327-0805d380-7203-11eb-9d4d-a618b66aafe8.png)

`:GuiAdaptiveFont 1`:  
![GuiAdaptiveFont 1](https://user-images.githubusercontent.com/11207308/108421364-17851c80-7203-11eb-8fca-16aec741fbce.png)

Adaptive font does not work on all platforms and UI styles.

### GuiAdaptiveStyle
Changes the UI widget style of Neovim Qt. This is especially useful on Windows/MacOS, where some elements of the native styles are not adaptive.  

You can list all styles available with `:GuiAdaptiveStyleList`. The style `Fusion` is usually available on all platforms.

To revert to the default style, call `:GuiAdaptiveStyle` with no arguments.

`:GuiAdaptiveStyle` (Default):  
![GuiAdaptiveStyle 0](https://user-images.githubusercontent.com/11207308/108420874-5ff00a80-7202-11eb-8881-4634bd347510.png)

`:GuiAdaptiveStyle Fusion`:  
![GuiAdaptiveStyle 1](https://user-images.githubusercontent.com/11207308/108420878-61b9ce00-7202-11eb-8050-8a3f6128399e.png)

### GuiFont
Change the font used by Neovim Qt.

A GUI font dialog is available to aid font selection, call `:GuiFont *`.

You may see these errors:
  - `{Font Name} is not a fixed pitch Font`
  - ` Warning: Font {Font Name} reports bad fixed pitch metrics`

You can override this warning with `:GuiFont! {Font Name}`.

The following attributes are available:
```
hXX - height is XX in points (can be floating-point)
wXX - weight is XX
b   - bold weight
sb  - semibold weight
l   - light weight
i   - italic
```

To view the active font, call `:GuiFont` with no arguments.  

### GuiLinespace
Adds additional space between rows of text in NeovimQt.

Specify the number of pixels to be added between rows.

`:GuiLinespace 10`:  
![GuiLineSpace 10](https://user-images.githubusercontent.com/11207308/108428102-12789b00-720c-11eb-8a02-44a50647455f.png)
k

Any integer value greater than 0 is valid. You can view the current value by calling `:GuiLinespace` with no arguments.  

This setting can also be configured in `init.vim` via `:set linespace=...`.

### GuiPopupmenu
Enables the Neovim GUI Popupmenu feature, `ext_popupmenu`.
Renders the completion menu in Qt, instead of within the Neovim terminal UI.  

This feature can be disabled with `:GuiPopupmenu 0`.

### GuiRenderLigatures
Modifies the rendering logic to support font ligatures.

By default, text is rendered character-by-character on the grid.

With the option enabled, text is rendered line-by-line, enabling ligatures spanning multi-characters.

This option may also alleviate text-clipping on some italic fonts. See [Issue 154](https://github.com/equalsraf/neovim-qt/issues/154).

`:GuiRenderLigatures 0` (Default):  
![GuiRenderLigatures 0](https://user-images.githubusercontent.com/11207308/108427793-b0b83100-720b-11eb-9710-5c243e88fb89.png)

`:GuiRenderLigatures 1`:  
![GuiRenderLigatures 1](https://user-images.githubusercontent.com/11207308/108427755-a5650580-720b-11eb-8772-b21775653951.png)

### GuiScrollBar
Renders an GUI scrollbar attached to the active buffer.  

`:GuiScrollBar 0` (Default):  
![GuiScrollBar 0]()

`:GuiScrollBar 1`:  
![GuiScrollBar 1]()

### GuiTabline
Enables the Neovim GUI Tabline feature, `ext_tabline`. Renders Vim Tabs in Qt, instead of within the Neovim terminal UI.  

This feature can be disabled with `:GuiTabline 0`.

Note, this feature renders **tabs**, and **not buffers**. The standard concept of an editor tab is similar to a Vim "buffer", and a Vim "tab" is more similar to a saved view.

### GuiWindowOpacity
```vim
" ../ginit.vim
GuiWindowOpacity 0.9
```

Other
### GuiClipboard
> _**See also** [Neovim Provider#Clipboard](https://neovim.io/doc/user/provider.html#provider-clipboard)_ <br/>
_**Warning** This feature is experimental. See related Issue: [#298.](https://github.com/equalsraf/neovim-qt/issues/298)._

Usage:
```vim
" ginit.vim
if exists(':GuiClipboard')
  call GuiClipboard()
endif
```
### GuiAdaptiveStyleList
### GuiDrop
### GuiForeground
### GuiLoaded
### GuiMousehide
### GuiShowContextMenu
### GuiTreeviewHide
### GuiTreeviewShow
### GuiTreeviewToggle
### GuiWindowFullScreen
### GuiWindowMaximized


## Advanced Startup Configuration

Several options can be set immediately on startup. These settings will take effect even before `ginit.vim` is loaded. This is useful for options like `ext_linegrid`, or to prevent `GuiTabline` flicker on startup.  

Each platform has a slightly different configuration scheme. We utilize Qt's [QSettings](https://doc.qt.io/qt-5/qsettings.html) library.

### Option Names
- **ext_linegrid** (true/false): Enables or disables the latest neovim rendering protocol. 
- **ext_tabline** (true/false): Equivalent to `:GuiTabline`, useful for preventing startup flicker.
- **ext_popupmenu** (true/false): Equivalent to `:GuiPopupmenu`.

### Windows
Windows stores its settings in the registry at `Computer\HKEY_CURRENT_USER\Software\nvim-qt\nvim-qt`.

You can change the values with `regedit.exe`:
![Registry Editor: Computer\HKEY_CURRENT_USER\Software\nvim-qt\nvim-qt](https://user-images.githubusercontent.com/1336115/65166477-19144900-da41-11e9-80f6-fcb1f0041eb6.png)

TODO: Add some `.reg` files for common settings, ext_linegrid, ext_tabline.

### Linux
Linux stores its settings in `~/.config/nvim-qt/nvim-qt.conf`.

Here is an example file:
```
[General]
ext_linegrid=true
ext_tabline=false
```

### MacOS
TODO

## GuiDropCustomHandler
This feature allows users to intercept or override Drag & Drop events.

Here is a sample function for your `vimrc`:
```
" Drag & Drop: echo 'You just opened: {filename}` before opening the file.
function! GuiDropCustomHandler(...)
	let l:fnames = deepcopy(a:000)
	let l:args = map(l:fnames, 'fnameescape(v:val)')

	for l:file in l:args
		echo "You just opened: " . l:file
		exec 'drop '.join(l:args, ' ')
	endfor
endfunction
```

For more information see `:help GuiDrop` or [Pull Request 669](https://github.com/equalsraf/neovim-qt/pull/669).

