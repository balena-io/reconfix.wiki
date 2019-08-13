# Mapping keyword

* `mapping` keyword is used, but based on the recent discussion, it should really be something like `$mapping` to avoid clashes with internal Jelly Schema keywords and 3rd party keywords registered via `ScopeBuilder`

## Target definitions

* Stored in the `mapping.targets` keyword
* Allowed only in the root object

### Examples

#### Allowed

```yaml
mapping:
  targets:
    foo: bar
properties:
  - foo: {}
```

#### Not allowed

```yaml
properties:
  - foo:
      mapping:
        targets:
          foo: bar
```

#### Target with a single file

```yaml
mapping:
  targets:
    config-json:            # Target name
      type: file            # Single file
      format: config-json   # Format to use for (de)serialization
      location:             # Location of the file
        partition: boot     # Partition name, index or UUID
        path: /config.json  # Full file path within the partition
```

`boot` partition is mounted in the `/mnt/boot` folder for example. The full path of the file is then `/mnt/boot/config.json`.

#### Target with multiple files

```yaml
mapping:
  targets:
    system-connections:           # Target name
      type: fileset               # Multiple files, set of files
      format: ini                 # Format to use for (de)serialization
      location:                   # Location of the files
        partition: boot           # Partition name, index or UUID
        include: \-wifi$          # OPTIONAL Only matching files included
        exclude: \.ignore$        # OPTIONAL Matching files are ignored
        path: /system-connections # Full folder path within the partition
```

Why `include` & `exclude` keywords and not just `pattern`? Simplicity. It's easier to write two simple regular expressions instead of one with negative lookahead, etc.

## Properties mapping

Refresher:

* dry json
  * data structured in a way that they do conform to the Jelly Schema
  * also know as form data (in the UI form, etc.)
* wet json
  * data structured in a way that they're accepted by the target format for serialization

### Examples

#### Simple mapping

```yaml
mapping:
  targets:
    config-json: {}
properties:
  - wifiNetwork:
      properties:
        - ssid:
            type: string
            mapping:
              target: config-json   # Target name
              path: $.ssid          # Full path in the wet
        - password:
            type: string
            mapping:
              target: config-json   # Target name
              path: $.psk           # Full path in the wet
```

Dry:

```json
{
  "wifiNetwork": {
    "ssid": "foo",
    "password": "bar"
  }
}
```

Wet:

```json
{
  "ssid": "foo",
  "psk": "bar"
}
```