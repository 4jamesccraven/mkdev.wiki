# Utilities
Mkdev supports shell completions and man pages natively, and both can be
generated at runtime using environment variables. Note that the steps in this
guide are unnecessary if you are using Nix, regardless of installation method.
The only exception is if you desire elvish or powershell completions.

Mkdev's command line is powered by [`clap.rs`](https://crates.io/crates/clap),
and makes heavy use of its supplemental crates for generating completions.
While the documentation here should serve you well, if you run into issues the
documentation for `clap_complete` or `clap_mangen` may also help.

## Shell Completions
To generate shell completions, mk uses `EnvComplete` to output the correct
style of shell completions. Because of its dependency on `clap_complete`,
mkdev only supports the following shell completions
- bash
- zsh
- fish
- elvish
- powershell

### Bash
```Bash
echo "source <(COMPLETE=bash mk)" >> ~/.bashrc
```

### Zsh
```Bash
echo "source <(COMPLETE=zsh mk)" >> ~/.zshrc
```

### Fish
```Bash
echo "source (COMPLETE=fish mk | psub)" >> ~/.config/fish/config.fish
```

### Elvish
```Bash
echo "eval (E:COMPLETE=elvish mk | slurp)" >> ~/.elvish/rc.elv
```

### Powershell
```Powershell
$env:COMPLETE = "powershell"
echo "mk.exe | Out-String | Invoke-Expression" >> $PROFILE
Remove-Item Env:\COMPLETE
```

## Man Page
Installing the man page requires super user access, and is not
officially supported for Windows.
```Bash
MAN_PAGE=1 mk > mk.1
sudo mkdir -p /usr/local/share/man/man1
sudo cp mk.1 /usr/local/share/man/man1/
sudo mandb  # optional, updates man-db cache
```
