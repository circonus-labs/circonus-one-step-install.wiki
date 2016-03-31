## Registration options

Registration can be customized by overriding defaults and/or providing custom data to be used in configuration templates. A custom registration options configuration file in JSON format can be pre-installed or placed on the system as part of configuration management or orchestration. The options are *additive*, more specific options will override a setting of the same name.

The options are used when setting and interpolating specific fields within the configuration templates.

### Replacement fields

1. Check - `display_name`, `metric_limit`, and `target`
2. Graph - `title` and `description`
3. Worksheet - `title` and `description`

### Interpolation fields

1. Check - `display_name` and `target`
2. Graph - `title` and `description`
3. Worksheet - `title` and `description`

### Tags

Tags are special case, if specified in the custom options configuration, they will be **added** to the default tags created by cosi.


### Default configuration data

```json
{
    host_name: default is what is returned from os.hostname()
    host_target: default is first non-loopback ip address returned from os.networkInterfaces
    host_tags: [] array of strings to *add* as tags to everything (check, graph, worksheet)
    host_vars: {} interpolation data made available to everything (check, graph, worksheet)
    check: {
        display_name: default from template
        target: default from template
        tags: default cosi tags
        metric_limit: default from template
        vars: {},
        check-id: {
            display_name:
            target:
            tags:
            metric_limit:
            vars:
        }
    }
    graph: {
        title:
        tags:
        vars:
        graph-id: {
            title:
            tags:
            vars:
            graph-item: {
                title:
                tags:
                vars:
            }
        }
    }
    worksheet: {
        description:
        title:
        tags:
        vars:
        worksheet-id: {
            description:
            title:
            tags:
            vars:
        }
    }
}
```
