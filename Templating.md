## Handlebars
...

## Handling Data
...
### Dynamic Partials
In order to include partial based on data the handlebars helper dynamicPartial can be used. please follow the examples on this page: [Handlebars Page](../tree/develop/source/demo/pages/handlebars/handlebars.hbs)

### Passing data to partials
data is passed either by the global data object, by providing an object or by passing it directly as options in the include tag.

Object: `{{> "modules/mymodule/mymodule" modules.mymodule}}`

Params: `{{> "modules/mymodule/mymodule" title="Today is Thursday" state="cloudy"}}`

## Precompiled Templates (JS)
To use precompiled Templates (bundled with the js-package) you need to do these things:

1. create a handlerbars file with this pattern `modulename_templatename.hbs.js` inside the module-folder.
2. write your template using handlebars syntax. (todo: for extending handle-bars helper use ...)
3. use your created template as this:

### Using Precompiled template
