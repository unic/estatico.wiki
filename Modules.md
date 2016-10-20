modules are ... and include a .hbs, .scss, .js .md and a data.js file.

## Creating a module

you can add a new module to your project by running the scaffold task

`gulp scaffold`
- choose module
- name your module, will be transformed to machine-code for filenames, classnames & pluginnames
- decide wether you need a JS and a CSS file

### scaffold template

when creating a new module using the scaffold task a template/boilerplate is used to create it. it is located here: `./source/modules/.scaffold`

### manually adding a module
if you prefer adding a module by yourself you need to add the following files in order to make it work:

| filename | description |
| -------- | ----------- |
| module.hbs | handlebars template |
| module.js | javascript boilerplate |
| module.md | markdown file for preview documentation |
| module.data.js | data structure of module |


## Extending modules

### adding partials
in case you want to separate your module template you can add partials, this files need to have a underscore suffix, e.g. _list_item.hbs - these files have no dependencies to a data.js file and a markdown file.