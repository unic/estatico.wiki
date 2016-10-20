
| filename | description |
| -------- | ----------- |
| page.hbs | handlebars template for the html output |
| page.data.js | data structure of page, meta-informations & data |

## Adding a page

`gulp scaffold`

- choose Page
- name your page

### Scaffold template
When creating a new page using the scaffold task a template/boilerplate is used to clone it. it is located here: ./source/pages/.scaffold. in these template-files are placeholders that get replaced with your page name {{name}}. feel free to change the templates to your project-specific needs.

## Extending a page

### Meta data
Data defined in the meta object of the page.data.js is mainly used for the index-page. please refer to [Index](index) for available options.

### Adding modules
In order to add created modules you have to do two things.

1. require the data from the created module in the data.js of your page. e.g. `modules: { mymodule: requireNew('../../modules/mymodule/mymodule.data.js') }`
2. include the module-template in the handlebars template. e.g. {{> "modules/mymodule/mymodule" modules.mymodule}} 

### Using layouts
By default a page uses the layouts/layout file as base (except when you change the scaffold-template for pages).