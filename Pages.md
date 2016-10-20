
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

## Adding modules
## Using layouts
By default a page uses the layouts/layout file as base (except when you change the scaffold-template for pages).