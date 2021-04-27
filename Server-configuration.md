Branch is hosted on Jack's servers. This page provides an overview of the server set-up.

## Google page speed module

The server has the [Google page speed](https://developers.google.com/speed/pagespeed/module/) running on it.

This runs a number of tasks which boost the performance of the site. 

### CSS and JS treatment

CSS and JS files are automatically minified when served. This means we do not need to run separate build tasks, such as gulp or grunt files, to achieve minification.
