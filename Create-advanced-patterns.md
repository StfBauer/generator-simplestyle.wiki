The use of Handlebars allows to merge simple patterns together to more advanced advanced UI elements. The style guide stores each pattern with an unique name that can be found in the `app/_config/pattern.config.json`.

```json
{
    "patterns": [
        {
            "title": "01-your-first-atom",
            "description": "",
            "filename": "01-your-first-atom",
            "filepath": "atoms/01-your-first-atom.hbs"
        },
...
```

The filename of a pattern can be used for reference when patterns should be combined together. The following file is an example for the first pattern.

```handlebars
<!-- 01-pattern-file -->
<h1>This is the first pattern</h1>
```

This pattern should be referenced in a second file.

```handlebars
<!-- 02-pattern-file -->
<h2>This is the second pattern</h2>
```

To reference the first pattern simply add the following line to the second file: ```{{> 01-pattern-file }}
The resulting code looks is:

```handlebars
<!-- 02-pattern-file -->
{{> 01-pattern-file }}
<h2>This is the second pattern</h2>
```

The result of the combination of both templates should be displayed in the style guide like shown in the following screenshot.

![combined patterns](https://github.com/StfBauer/generator-simplestyle/blob/master/assets/combine-patterns.png?raw=true)


