To configure your packages that NeduSys installs put the follow in /etc/nedusys/sys.lua

```lua
packages = {
  "discord",
  "neovim",
  -- add packages as needed 
}

nedu.packages(packages)
```

Then run ``sudo nedusys-gen``