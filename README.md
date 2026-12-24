# multiple-sass

## Check root-relative favicon in the production preview

[index.html](index.html) references `/vite.svg`, while page artwork uses local `src/` paths. After `npm run build`, inspect the favicon request in `npm run preview` and verify the built output contains the referenced favicon. If deploying this demo under a path prefix, also test the built asset URLs from that prefix rather than relying on the development server's root.
