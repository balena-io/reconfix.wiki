# Mapping keyword

* `mapping` keyword is used, but based on the recent discussion, it should really be something like `$mapping` to avoid clashes with internal Jelly Schema keywords and 3rd party keywords registered via `ScopeBuilder`
* as this will be implemented from scratch, anything can be changed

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

#### Simple mapping with target inheritance

```yaml
mapping:
  targets:
    config-json: {}
properties:
  - wifiNetwork:
      mapping:
        target: config-json         # Target name for all child properties
      properties:
        - ssid:
            type: string
            mapping:
              path: $.ssid          # Full path in the wet
        - password:
            type: string
            mapping:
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

#### Simple mapping with target and path inheritance

> This allows user to write some Jelly Schema in an easy way, but it seems to be harder
> to understand. I'd probably recommend to remove this feature (path inheritance) and
> allow target inheritance only. In other words, require mapping.path for every property
> if there's mapping.target defined / inherited.

```yaml
mapping:
  targets:
    config-json: {}
properties:
  - wifiNetwork:
      mapping:
        target: config-json         # Target name for all child properties
        path: $                     # Wet path prefix for all child properties
      properties:
        # mapping.target is inherited from parent
        # mapping.path prefix is used from parent, full path is $inherited +
        #   property name
        - ssid:
            type: string
        - password:
            type: string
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

Notice the change here, it's no longer `psk`, because the wet path was constructed from:

* `properties[0].wifiNetwork.mapping.path` value => `$`
* `properties[0].wifiNetwork.properties[1].$key` => `password`

Which is then `$.password`.

```json
{
  "ssid": "foo",
  "password": "bar"
}
```

#### Target with multiple configuration files

```yaml
mapping:
  targets:
    system-connections:
      type: fileset
      format: ini
      location:
        partition: resin-boot
        # All files with .ignore suffix are ignored by NM -> ignore
        # All files with .nmconnection suffix are created by NM when
        # configured via wifi-connect (aka dbus) from the container -> ignore
        ignore: \.(ignore|nmconnection)$
        path: /system-connections
properties:
  - networks:
      type: array
      # We must ensure that SSIDs are unique
      uniqueItems:
        - $.ssid
      items:
        properties:
          - ssid:
              type: string
              mapping:
                # Full path in the single file wet
                path: $.wifi.ssid
          - password:
              type: password
              mapping:
                # Full path in the single file wet
                path: $.wifi-security.psk
        mapping:
          # system-connections target is fileset, it must be defined on the
          # `type: array` object and is also inherited for all child properties
          # (ssid, password)
          target: system-connections
          # template is a Jelly Schema representing -> wet <- file structure
          #
          #  - this schema is used to validate configuration file content
          #  - this schema is used to generate initial wet structure for
          #    a newly added network
          template:
            properties:
              - connection:
                  properties:
                    - type:
                        type: string
                        default: wifi
                    - id:
                        type: system-connection-id
                        generate: true
              - wifi:
                  properties:
                    - hidden:
                        type: bool
                        default: true
                    - mode:
                        type: string
                        default: infrastructure
              - wifi-security:
                  properties:
                    - auth-alg:
                        type: string
                        default: open
                    - key-mgmt:
                        type: string
                        default: wpa-psk
              - ipv4:
                  properties:
                    - method:
                        type: string
                        default: auto
              - ipv6:
                  properties:
                    - method:
                        type: string
                        default: auto
                    - addr-gen-mode:
                        type: string
                        default: stable-privacy
```

Dry:

```json
{
  "networks": [
    {
      "ssid": "foo",
      "password": "bar"
    },
    {
      "ssid": "bar",
      "password": "baz"
    }
  ]
}
```

Wet(s):

```json
{
  "connection": {
    "type": "wifi",
    "id": "some-generated-id"
  },
  "wifi": {
    "hidden": true,
    "mode": "infrastructure",
    "ssid": "foo"
  },
  "wifi-security": {
    "auth-alg": "open",
    "key-mgmt": "wpa-psk",
    "psk": "bar"
  },
  "ipv4": {
    "method": "auto"
  },
  "ipv6": {
    "method": "auto",
    "addr-gen-mode": "stable-privacy"
  }
}
```

&

```json
{
  "connection": {
    "type": "wifi",
    "id": "another-generated-id"
  },
  "wifi": {
    "hidden": true,
    "mode": "infrastructure",
    "ssid": "bar"
  },
  "wifi-security": {
    "auth-alg": "open",
    "key-mgmt": "wpa-psk",
    "psk": "baz"
  },
  "ipv4": {
    "method": "auto"
  },
  "ipv6": {
    "method": "auto",
    "addr-gen-mode": "stable-privacy"
  }
}
```
