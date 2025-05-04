Mkdev is configured via a configuration file located at
`$XDG_CONFIG_HOME/mkdev/config.toml`. A default one is generated the first time
mkdev attempts to interact with it if one does not exist, and can be edited
from that point on. Currently mkdev allows configuration of two things: the
directory where your recipes get stored, and text subsitutions to perform when
building a recipe.

## Default Configuration File
```TOML
recipe_dir = "NULL"

[subs]
day = "date +%d"
dir = "mk::dir"
month = "date +%m"
name = "mk::name"
user = "whoami"
year = "date +%Y"
```

> [!NOTE]
> Values marked as "NULL" are actually not present in the default configuration,
> but are marked here for transparency of the config structure

## Format Specification

### Top-Level Keys and Tables
| Key        | Type            | Default                                                  |
|------------|-----------------|----------------------------------------------------------|
| recipe_dir | path [optional] | Null (evaluates to `$XDG_DATA_HOME/mkdev`)               |
| Subs       | table           | See below.                                               |


#### Table `subs`
any number of:
| Key    | Type          | Default    |
|--------|---------------|------------|
| STRING | COMMAND[[1]](#type-definitions) | See below. |


##### Default Values
| string | command    |
|--------|------------|
| dir    | mk::dir    |
| user   | `whoami`   |
| day    | `date +%d` |
| month  | `date +%m` |
| name   | mk::name   |
| year   | `date +%Y` |


### Type Definitions
1. **string**: a string of text
2. **path**: a system path to a resource, file, or directory.
3. **command**: one of:
    1. A command to be passed to the operating system, e.g., `ls -l | grep hello.txt`
    2. One of the following special mkdev escapes:
        1. `mk::dir`: The name of the directory in which the recipe is being instantiated
        2. `mk::name`: The name of the project being instantiated, as defined by `mk evoke -n NAME`
4. **table**: A TOML table that begins with `[TABLE_NAME]`, e.g., `[subs]`
