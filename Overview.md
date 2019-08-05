# Reconfix Overview

## Components

Reconfix consists of two main components:

* targets & file formats
* data transformation

## Flow overview

### Read data

1. Prepare

* [register](https://github.com/balena-io-modules/jellyschema/blob/next-0.12/examples/keyword.rs)
  `mapping` keyword for the schema

2. Compile

* read schema
* compile schema (aka validation)

3. Read data

* read targets information from the schema
  * location and transform to real paths
* read targets
  * configuration data (discard comments, etc.)
  * file metadata
  
4. Transform

* transform wet to dry json
  * defined in the schema
  * remove unknown properties, but keep them

5. Share output

* keep the reconfix state
  * targets meta data
  * unknown properties
* output is dry JSON

### Configure

User has dry JSON & schema now. Dry JSON can be edited and data validated
against schema.

### Write back

1. Validate

* validate dry JSON against the schema

2. Transform

* transform dry to wet
* remove / merge back _unknown properties_

3. Write back

* ensure that the targets weren't modified since they were read
* write back wet JSON to configuration files
  * or delete files if they're no longer present in the wet (like removed
    WiFi connection)
  * or ignore files if the configuration wasn't modified by the user (dry)
  * temporary files, sync data & meta data, rename
* roll back everything if anything bad happens

## Target

Target encapsulates single or multiple configuration files. Target definition
consists of:
                                                            
* target type
* configuration file(s) location
  * partition index, name or UUID
  * path (within the partition)
* format

An example:

```yaml
mapping:
  targets:
    config-json:
      type: file
      format: config-json
      location:
        partition: resin-boot
        path: /config.json
```

* `type` - `file` (single file) or `fileset` (multiple files)
* `location`
  * `partition` - partition name, index or UUID
  * `path` - path within the partition
* `format` - target data format

The `path` keyword value meaning depends on the `type` keyword value. It's a
single file path if the `type` value is set to `file`. It's a folder path if
the `type` value is set to `fileset`.

In case of `fileset`, `location` can contain `exclude` / `include` keywords which
is a regex pattern used to exclude / include files from the list (all files are
read by default). An example how to ignore files with the `.ignore` extension:

```yaml
mapping:
  targets:
    system-connections:
      type: fileset
      format: system-connection
      location:
        partition: 1
        exclude: \.ignore$
        path: /system-connections
```

Target is responsible for:

* reading configuration files
* reading configuration files meta data
* writing configuration files
* syncing configuration file content and meta data to disk
* ensuring that the configuration file content wasn't modified
  * the whole flow is read -> process -> write back and we have to be sure that the
    file wasn't modified in between read & write back operations
* rolling back changes
  * this is important, because our write back operation can succeeds with couple
    of files / targets, but some of them may fail and if this happens we have to
    roll back everything back, even the successfully written files

## File format

File format is responsible for the file content to wet JSON transformation and is
used by the target. Examples:

* binary file -> base64 encoded string
* text file -> array of lines
* YAML -> JSON
* JSON -> JSON

If the dry representation follows the schema structure, generic file formats
like `json`, `yaml`, ... can be used. One has to use custom file format
(like `config-json`) if there's a special transformation required.

File format is responsible for:

* file content transformation to wet json
* wet json transformation to file content

## Data transformation

Wet to dry and dry to wet transformations.

### Examples

#### Simple property

Schema:

```yaml
mapping:
  targets:
    config-json: ...
properties:
  - advanced:
      properties:
        - persistentLogging:
            type: boolean
            mapping:
              target: config-json
              # $ = path from the wet root
              path: $.persistentLogging
```

Wet:

```json
{
    "targets": {
        "config-json": {
            "wet": {
                "persistentLogging": true    
            }
       }    
    }
}
```

Dry:

```json
{
    "advanced": {
        "persistentLogging": true    
    }
}
```

#### Target inheritance

Example of `mapping.target` inheritance. Properties can overwrite it.

Schema:

```yaml
mapping:
  targets:
    config-json: ...
properties:
  - advanced:
      mapping:
        # All advanced.* properties have `config-json` target
        target: config-json
      properties:
        - persistentLogging:
            type: boolean
            mapping:
              # $ = path from the wet root
              path: $.persistentLogging
```

Wet:

```json
{
    "targets": {
        "config-json": {
            "wet": {
                "persistentLogging": true            
            }
        }
    }
}
```

Dry:

```json
{
    "advanced": {
        "persistentLogging": true    
    }
}
```

#### Whole object mapping

An example how to map the whole object without a need to map every property of it.

Schema:

```yaml
mapping:
  targets:
    config-json: ...
properties:
  - advanced:
      properties:
        - persistentLogging:
            # No mapping, 1:1 mapping
            type: boolean
      mapping:
        # The whole advanced object is mapped to the wetHere object
        target: config-json
        path: $.wetHere
``` 

Wet:

```json
{
    "targets": {
        "config-json": {
            "wet": {
                "wetHere": {
                    "persistentLogging": true
                }                    
            }        
        }
    }
}
```

Dry:

```json
{
    "advanced": {
        "persistentLogging": true
    }
}
```

#### Template

An example how to store additional properties in the wet for new objects.

Schema:

```yaml
mapping:
  targets:
    config-json: ...
properties:
  - network:
      type: object?
      properties:
        - id:
            type: system-connection-id # Custom data type registered by reconfix
            hidden: true               # No UI
            readOnly: true             # If present, can't modify
            generate: true             # If not present, generate it
            mapping:
              path: @.connection.id
        - ssid:
            type: string
            mapping:
              # Parent has target, inherited
              # Parent has path, @ here, real path is computed as $.system-connection.wifi.ssid
              path: @.wifi.ssid            
        - password:
            type: password
            mapping:
              # Parent has target, inherited
              # Parent has path, @ here, real path is computed as $.system-connection.wifi-security.psk
              path: @.wifi-security.psk
      mapping:
        target: config-json
        path: $.system-connection
        template:
          # Template for new network
          connection:
            type: wifi            
          wifi:
            hidden: true
            mode: infrastructure
          wifi-security:
            auth-alg: open
            key-mgmt: wpa-psk
          ipv4:
            method: auto
          ipv6:
            addr-gen-mode: stable-privacy
            method: auto
```

Dry:

```json
{
    "network": {
        "ssid": "foo",
        "password": "foopass"    
    }
}
```

Wet:

```json
{
    "targets": {
        "config-json": {
            "wet": {
                "system-connection": {
                    "connection": {
                        "type": "wifi",
                        "id": "some-generated-id"        
                    },
                    "wifi": {
                        "ssid": "foo",
                        "hidden": true,
                        "mode": "infrastructure"
                    },
                    "wifi-security": {
                        "auth-alg": "open",
                        "key-mgmt": "wpa-psk",
                        "psk": "foopass"        
                    },
                    "ipv4": {
                        "method": "auto"    
                    },
                    "ipv6": {
                        "addr-gen-mode": "stable-privacy",
                        "method": "auto"        
                    }       
                }            
            }        
        }   
    }
}
```

### Array

An example how to map array and relative properties of objects inside the array.

Schema:

```yaml
mapping:
  targets:
    config-json: ...
properties:
  - networks:
      type: array
      items:
        properties:
          - ssid:
              type: string
              mapping:
                # Parent is array with path, merged to $.wifiNetwork[X].wifi.ssid where X is index of current object
                path: @.wifi.ssid
          - password:
              type: string
              mapping:
                # Parent is array with path, merged to $.wifiNetwork[X].wifi-security.psk where X is index of current object
                path: @.wifi-security.psk
      mapping:
        target: config-json
        path: $.wifiNetworks
```

Wet:

```json
{
    "targets": {
        "config-json": {
            "wet": {
                "wifiNetworks": [
                    {
                        "wifi": {
                            "ssid": "foo"        
                        },
                        "wifi-security": {
                            "psk": "foopass"
                        }              
                    },
                    {
                        "wifi": {
                            "ssid": "bar"        
                        },
                        "wifi-security": {
                            "psk": "barpass"
                        }              
                    }
                ]              
            }    
        }    
    }
}
```

Dry:

```json
{
    "networks": [
        {
            "ssid": "foo",
            "password": "foopass"
        },
        {
            "ssid": "bar",
            "password": "barpass"
        },
    ]  
}
```

#### Array and fileset target

#### Template

An example how to store additional properties in the wet for new objects.

Schema:

```yaml
mapping:
  targets:
    system-connections:
      type: fileset
      format: ...
properties:
  - networks:
      type: array
      uniqueItems:
        # This needs to be fixed in the Jelly Schema, I just realized that I've
        # reimplemented it in a wrong way, currently there's `$.`, not `@.`
        - @.id
      items:
        properties:
          - id:
              type: string
              minLength: 1
              mapping:
                path: $.connection.id
          - ssid:
              type: string
              mapping:
                # Parent has target, inherited
                # Full path in the ini file
                path: $.wifi.ssid            
          - password:
              type: password
              mapping:
                # Parent has target, inherited
                # Full path in the ini file
                path: $.wifi-security.psk
        mapping:
          # Be aware, this mapping is on the `networks.items` level!
          template:
            # Template for new network
            connection:
              type: wifi            
            wifi:
              hidden: true
              mode: infrastructure
            wifi-security:
              auth-alg: open
              key-mgmt: wpa-psk
            ipv4:
              method: auto
            ipv6:
              addr-gen-mode: stable-privacy
              method: auto
      mapping:
        # Be aware, this mapping is on the `networks` level!
        target: system-connections
        filename: @.id
```

Dry:

```json
{
    "networks": [
        {
            "id": "foo",
            "ssid": "foo",
            "password": "foopass"    
        },
        {
            "id": "bar",
            "ssid": "bar",
            "password": "barpass"    
        }
    ]
}
```

Wet:

```json
{
    "targets": {
        "system-connections": {
            "files": [
                {
                    "filename": "foo",
                    "wet": {
                        "connection": {
                            "type": "wifi",
                            "id": "foo"        
                        },
                        "wifi": {
                            "ssid": "foo",
                            "hidden": true,
                            "mode": "infrastructure"
                        },
                        "wifi-security": {
                            "auth-alg": "open",
                            "key-mgmt": "wpa-psk",
                            "psk": "foopass"        
                        },
                        "ipv4": {
                            "method": "auto"    
                        },
                        "ipv6": {
                            "addr-gen-mode": "stable-privacy",
                            "method": "auto"        
                        }                      
                    }                
                },
                {
                    "filename": "bar",
                    "wet": {
                        "connection": {
                            "type": "wifi",
                            "id": "bar"        
                        },
                        "wifi": {
                            "ssid": "bar",
                            "hidden": true,
                            "mode": "infrastructure"
                        },
                        "wifi-security": {
                            "auth-alg": "open",
                            "key-mgmt": "wpa-psk",
                            "psk": "barpass"        
                        },
                        "ipv4": {
                            "method": "auto"    
                        },
                        "ipv6": {
                            "addr-gen-mode": "stable-privacy",
                            "method": "auto"        
                        }                      
                    }
                }                       
            ]
        }
    }
}
```
