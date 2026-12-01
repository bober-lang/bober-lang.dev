# bober-lang.dev

The website of the Bober programming language: `install.sh`, served as https://bober-lang.dev/install.sh, and the docs at
https://docs.bober-lang.dev, plain HTML made of `pages/` and what bober prints: `bober skill`, `bober doc` and the spec,
in XML as bober's `src/spec.bob` writes it, which `spec.bob` reads. `highlight.bob` colours the Bober in it as
bober's VS Code extension does: by TypeScript's grammar, and its names by what `bober lsp` tells of them (`tokens.bob`), a
bober whose server tells nothing leaving the grammar's guess.

Build locally with `bober` and `cmark-gfm` on `PATH`: `bober run build.bob spec.xml` writes the site to `site/`, and
`bober run build.bob` one without the spec. `spec.xml` is on bober's edge release, where the Pages workflow takes it from.
`bober test` runs the tests.
