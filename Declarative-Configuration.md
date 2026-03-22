The mkdev flake also exposes a custom [home-manager](https://nixos.wiki/wiki/Home_Manager) module to allow
for declarative configuration of mkdev.

For a list of mkdev options see `mkdev-config(5)`. For versions older than 3.4.2 consult [this wiki page](https://github.com/4jamesccraven/mkdev/wiki/Configuration-Format-Specification)

## Example
```Nix
{ pkgs, inputs, ... }:

{
  nixpkgs.overlays = [
    inputs.mkdev.overlays.default
  ];

  home-manager.users.<USER> = {
    imports = [
      inputs.mkdev.homeManagerModules.default
    ];

    programs.mkdev = {
      enable = true;

      # This is the default value, it is not necessary to manually specify it.
      package = pkgs.mkdev;

      extraPackages = with pkgs; [
        mkf
      ];

      config = {
        # This must be set if you want declarative recipes.
        # Furthermore, it must set to a location in your home directory.
        #
        # Please note that variables aren't expanded, so "$HOME" cannot be used.
        recipe_dir = "/home/user/.config/mkdev/recipes";

        # See the configuration page for details
        subs = {
          day = "date +%d";
          dir = "mk::dir";
          name = "mk::name";
          month = "date +%m";
          user = "whoami";
          year = "date +%Y";
        };
      };

      # the nix expressions for your recipes can be generated automatically,
      # see below.
      recipes = [
        # Convert your recipes to nix by running `mk list -t nix`
      ];
    };
  };
}
```
#### Without the home-manager module

<details>
<summary>Example</summary>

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
</details>

## Generating Nix Recipes
### While imprinting
`mk imprint my-recipe -d "my cool recipe" --to-nix my-recipe.nix`

### Converting existing recipes
`mk list -t nix`

## Interoperability with Non-Reproducible Recipes
Reproducible recipes work much the same as non-reproducible ones and can
co-exist. The only real difference is that reproducible recipes rebuild
themselves when you rebuild your system. They can still be temporarily deleted,
however.
