# multiple-sass

## Where to make global style changes

[main.scss](src/styles/main.scss) imports [normalize.css](src/styles/normalize.css) and [general.css](src/styles/general.css) before its component rules. Change the general stylesheet for shared typography, and leave hero-specific edits in the Sass entry. Check the compiled cascade when a global rule appears not to apply.
