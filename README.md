# multiple-sass

## Keep the combined email control distinct from other buttons

The reusable blue button style lives in [general.css](src/styles/general.css), while `.hero .form .input` and `.hero .form .btn` in [main.scss](src/styles/main.scss) set adjoining left and right corner radii. If changing the global button radius, check the input/button seam in the hero separately from the header trial button. Change the form-specific rules if the combined control should remain visually joined.
