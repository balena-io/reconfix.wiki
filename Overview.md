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
