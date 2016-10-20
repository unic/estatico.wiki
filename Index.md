The index lists all pages, modules & styleguide elements. To control which item gets displayed on this index, the meta-data of each module or page can be updated.

## Meta-Object
Available meta-data that is relevant to the index.

| Key | Value | Description |
| --- | ----- | ----------- |
| title | String | Title of Module (does not affect sorting) |
| hideFromListing | Boolean | show/hide from listing in index, this may be relevant to modules that are not relevant for Integration or submodules that are not working without context |
| jira | String | JIRA-Ticket ID, the base can be edited in the index.hbs template. |
| feature | String | e.g. shop, cms, media |

## Template
Use the file `source/index.hbs` to change the output of the index-page.