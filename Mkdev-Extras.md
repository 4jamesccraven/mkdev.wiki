To make using mkdev more user friendly, some scripts can be found in this repository, under `/scripts`. Currently there is just one. These scripts are only supported for systems with `sh`. There are no plans currently to make Powershell scripts and similar for Windows, but I encourage creating issues if there is interest.

## Scripts
- `mkf`: a thin-wrapper around `mk` using `fzf` and `bat` to provide fuzzy finding capabilities.
    It supports evoking, deleting, and listing recipes.
    - Requirements: mkdev, [fzf](https://github.com/junegunn/fzf), and [bat](https://github.com/sharkdp/bat).

## Installing
### With Nix
The primary flake offers all current and will offer future scripts as a package, just like mkdev itself. For example, `mkf` could be installed like so (assuming flakes, see [the primary installation guide](https://github.com/4jamesccraven/mkdev/wiki/Installing#nixnixos) for more):

```nix
  environment.systemPackages = with pkgs; [
    inputs.mkdev.pacakges.${pkgs.system}.mkf
  ];
```

### Non-Nix, Posix-Compliant Systems
This one liner should get you the script you want, just change `SCRIPT_NAME` to a script in the repo (without .sh), e.g., `mkf`.
```
SCRIPT_NAME=script && sudo curl -L https://raw.githubusercontent.com/4jamesccraven/mkdev/main/scripts/$SCRIPT_NAME.sh -o /usr/local/bin/$SCRIPT_NAME && sudo chmod +x /usr/local/bin/$SCRIPT_NAME
```
