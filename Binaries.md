For now we automatically generate binary builds from the staging tag.

## Windows

Generated automatically by Appveyor, download from the [releases page](/equalsraf/neovim-qt/releases)

For it to work properly see [the windows installation guide of neovim](/neovim/neovim/wiki/Installing-Neovim#windows)

## Windows/Chocolatey

Keep in mind these are pre-release packages (you need to pass the `-pre` flag).

```
choco sources add -source https://ci.appveyor.com/nuget/equalsraf-neovim -name equalsraf-neovim
choco install -pre neovim
choco sources add -source https://www.myget.org/F/equalsraf/ -name equalsraf
choco install -pre neovim-qt
```

## OpenSUSE

OBS [packages](http://software.opensuse.org/package/neovim-qt-staging?search_term=neovim-qt) for OpenSUSE 13.2.
