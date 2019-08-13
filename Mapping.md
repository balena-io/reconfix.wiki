# Mapping keyword

* `mapping` keyword is used, but based on the recent discussion, it should really be something like `$mapping` to avoid clashes with internal Jelly Schema keywords and 3rd party keywords registered via `ScopeBuilder`

## Target definitions

* Stored in the `mapping.targets` keyword
* Allowed only in the root object

### Allowed

```yaml
mapping:
  targets:
    foo: bar
```

### Not allowed

```yaml
properties:
  - foo:
      mapping:
        targets:
          foo: bar
```

### Single file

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

### Multiple files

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