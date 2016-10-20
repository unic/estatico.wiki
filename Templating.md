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