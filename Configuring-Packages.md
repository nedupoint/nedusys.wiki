To configure your packages that NeduSys installs put the follow in /etc/nedusys/sys.lua

```lua
packages = {
  "firefox",
  "neovim",
  -- add packages as needed 
}
```

Then run ``sudo nedusys-gen``