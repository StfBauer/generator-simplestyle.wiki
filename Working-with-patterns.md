In general the style guide is based on Handlebars and use handlebar templates with the file extension `.hbs`. The storage location to store the template files can be found in the folder `app/_patterns`. Whenever a new pattern file will be added to one of the sub folders a gulp task detects to modification and adds the new created pattern to the configuration. This configuration is stored in the file `app/_config/pattern.conf.json`.

## Re-create configuration
In case the configuration file gets corrupted you can simple recreate a new file with all patterns. Before a new file will be created it is recommended to backup the current configuration. Simply rename or copy the file `app/_config/pattern.conf.json` to any other name. After the current configuration has been backup the following gulp task needs to be executed.

```
gulp gen-config
```

This will create a blank file of the configuration and search the `_patterns` folder for existing patterns.
![recreation SimpleStyle](https://github.com/StfBauer/generator-simplestyle/blob/master/assets/recreate-configuration.png?raw=true)