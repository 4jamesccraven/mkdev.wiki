Mkdev is designed to run on any modern operating system, using any modern
shell, provided it can make use of at least one of the following distribution
methods. If any of the *officially supported* methods fail, feel free to
[open an issue](https://github.com/4jamesccraven/mkdev/issues/new).

> [!NOTE]
> Currently all supported methods of installation besides releases require
> compiling mkdev. It is relatively lightweight, and this should not be
> difficult on any modern hardware

## Arch Linux (AUR)
Mkdev can be installed from the
[AUR](https://aur.archlinux.org/packages/mkdev), under the name `mkdev`. This
can be done with any AUR helper, such as `yay`.
```bash
yay -S mkdev
```

## Cargo
The most straight-forward way to install mkdev in most cases is to install it
with cargo. To get cargo/rustup, see [the official
documentation](https://www.rust-lang.org/tools/install).

Once you have installed Cargo, mkdev can be installed using the
following command:
```Bash
cargo install mkdev
```
Alternatively, it is possible to clone the repo and manually install it, like
so:
```Bash
git clone https://github.com/4jamesccraven/mkdev
cargo install
```

## Nix/NixOS
### Flakes (Recommended)
#### NixOS
Firstly, you'll want to add the mkdev flake as an input to your
system flake, like so:
```Nix
{
  description = "mkdev installation example";

  inputs = {
    nixpkgs.url = "github:nixos/nixpkgs?ref=nixos-unstable";
    mkdev.url = "github:4jamesccraven/mkdev";
  };

  outputs =
    {nixpkgs, ...}@inputs:
    {
       nixosConfigurations.HOSTNAME = nixpkgs.lib.nixosSystem {
         specialArgs = {
           inherit inputs;
         };
         modules = [
           ./configuration.nix
         ];
       };
    };
}
```
Then, you'll want to add the mkdev package to your system packages like so
```Nix
{pkgs, inputs}:

{
  environment.systemPackages = with pkgs; [
    # Other packages
    ...
    inputs.mkdev.packages.${pkgs.system}.mkdev
    ...
  ];
}
```

#### Non-NixOS, Flake-Enabled System
Use the following command:
```
nix profile install "github:4jamesccraven/mkdev#mkdev"
```

### Legacy (Discouraged)
<details>
<summary>Installation Instructions</summary>
While not recommended or officially supported, it is technically possible to
install mkdev using a legacy channels-based system.

You will need to manually patch the `package.nix` file in the repo. First, use
this command to prefetch the nix code needed to have the current revision of mkdev:
```Bash
nix-shell -p nix-prefetch-github --run "nix-prefetch-github --nix 4jamesccraven mkdev"
```
The command will output something like this:
```Nix
let
  pkgs = import <nixpkgs> {};
in
  pkgs.fetchFromGitHub {
    owner = "4jamesccraven";
    repo = "mkdev";
    rev = "c67759ffb0ebe75bfb65a101a097055d6884a658";
    hash = "sha256-oFmZ3/w43BMiD4+I+i0+7imMZVYEPy/4mW6cfvspGT8=";
  }
```
The part you want is specifically the `pkgs.fetchFromGitHub` call, including the attribute
set that follows it (containing `owner`, `rev`, etc.).

Copy [`package.nix`](https://github.com/4jamesccraven/mkdev/blob/main/package.nix) and paste
it into your configuration, altering the `source` value with the function call we just
generated with `nix-prefetch-github`. The final product will look something like this:
```Nix
{lib, pkgs}:

with pkgs;
rustPlatform.buildRustPackage {
  # Other attributes...

  src = pkgs.fetchFromGitHub {
    owner = "4jamesccraven";
    repo = "mkdev";
    rev = "c67759ffb0ebe75bfb65a101a097055d6884a658";
    hash = "sha256-oFmZ3/w43BMiD4+I+i0+7imMZVYEPy/4mW6cfvspGT8=";
  };

  cargoLock.lockFile = ./Cargo.lock;

  # ...
}
```
A couple of things to note: this is not, and never will be officially supported
by me. I have explained here how to make a package, not how to incorporate this
into your configuration. I have a couple of things I've had to manually package
this way before, so you can look into what I've done for inspiration if you
would like.

[4jamesccraven/nixos-configs/custom-derivations](https://github.com/4jamesccraven/nixos-configs/tree/main/custom-derivations)

</details>

## Binary Releases
Official binaries are released on each update. To see the most recent version,
navigate to [the release
page](https://github.com/4jamesccraven/mkdev/releases). While officially
supported, I currently do not have the capacity to test these. They are not
different from a manually compiled binary, but they are simply untested. Please
[open an issue](https://github.com/4jamesccraven/mkdev/issues/new) if you
encounter any issues, or would like to request binaries for different
architectures.
