## Config File

If set your config file will make use of your `XDG_CONFIG_PATH` placing the file at `XDG_CONFIG_PATH/bookmenu-py` otherwise it will fall back to
`~/.config/bookmenu-py`

The config file may be in 1 of 2 forms, a simple = seperated file, or a JSON file, however all

### Simple

As expected the simple format is quite simple

```
key1=value
key2=value
```

Comments are also supported with `#`, for example:

```
# This value is set to this because...
key=value
```

### JSON

The JSON format is quite simple 

```
{
    key1: value
    key2: value
    ...
}
```

#### Option List


## Command Line Options


## Bookmarks

Bookmark files can make use of 1 of 2 formats, simple seperator or JSON.

### Simple
The simple format is effectively simplified CSV, but also supports custom seperators.

If using "," as the seperator bookmarks should be listed in the following format:
```
Twitter,www.twitter.com
Google,www.google.com
```

### JSON
Much like the config, the JSON bookmark form is quite simple

```
{
    Twitter: www.twitter.com
    Google: www.google.com
{
```