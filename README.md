# multiple-sass

## Distinguish the two trial button contexts

The [HTML](index.html) contains two Start Free Trial buttons: one in `.header .actions`, outside a form, and one inside `.hero .form`. The latter has no explicit `type`, so its default behavior is form submission, while the header button cannot submit that form by default. When adding real interactions, give both explicit button types and test activation separately with dummy data; visual reuse of `.btn` does not establish a common submission flow.
