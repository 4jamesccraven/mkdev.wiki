# Making Mkdev Declarative on NixOS
It is possible to make make mkdev's config entirely declarative
using [home-manager](https://nixos.wiki/wiki/Home_Manager).

## Example
```Nix
{ pkgs, ... }:

{
  home-manager.users.YOUR_USER_NAME =
    let
      format = pkgs.formats.toml { };
      config = format.generate "config.toml" {
        recipe_dir = "/PATH/TO/NIX/CONFIG/assets/mkdev_recipes"; # or something similar

        subs = {
          day = "date +%d";
          user = "whoami";
          year = "date +%Y";
          dir = "mk::dir";
          month = "date +%m";
        };
      };
    in
    {
      xdg.configFile."mkdev/config.toml".source = config;
    };
}
```
