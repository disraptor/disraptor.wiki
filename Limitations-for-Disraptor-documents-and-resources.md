Disraptor can only operate reliably while imposing restrictions on its documents and resources.

## List of restrictions

- [URL paths must not be file-relative](#url-paths-must-not-be-file-relative)

## URL paths must not be file-relative

URL paths in scripts and stylesheets **must not** be file-relative. Disraptor is **not** able to resolve the following reference reliably:

```css
body {
  background-image: url("tiled-background.jpg");
}
```

Instead, use root-relative URL paths (or absolute URLs). 

```css
body {
  background-image: url("/img/tiled-background.jpg");
}
```

### Explanation

URL references in Disraptor documents and resources must either be absolute or root-relative. The correct context of file-relative URLs cannot be recovered; hence, they must be avoided.

In the following example, two routes are specified. One for a document (`/example → http://localhost:8080/`); one for stylesheets (`/css/* → http://localhost:8080/css/*`). In the example document, there is a reference to the stylesheet `/css/styles.css`:

**`http://localhost:8080/`**:

```html
<link rel="stylesheet" href="/css/styles.css">
```

The stylesheet contains the following styles of URL references: absolute, root-relative and file-relative.

**`http://localhost:8080/css/styles.css`**:

```css
@import "http://localhost:8080/css/base.css";
@import "/css/colors.css";
@import "typography.css";
```

The first two styles (absolute and root-relative URLs) can always be resolved correctly. The root-relative URL will recover its context via its route and resolve to `http://localhost:8080/css/colors.css`.

The third style (a file-relative URL) causes an issue. This will not match any Disraptor route because a Disraptor route has to begin with a slash: It’s always root-relative to the Discourse instance. Therefore, the last reference will resolve to `typography.css` (note the missing `http://localhost:8080/`), potentially pointing to a resource on the Discourse instance or to a non-existing object. It’s not possible for Disraptor to recover the original context of this reference without looking at the content of each document or resource at the language level.

For this reason, file-relative URLs must not be used in Disraptor applications. Every URL reference in your stylesheets and scripts has to be absolute or root-relative.