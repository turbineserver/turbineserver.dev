# turbineserver.dev

The documentation site of [turbine](https://github.com/turbineserver/turbine) and its add-ons, built
by juicer and published at https://turbineserver.dev.

- `site.toml`, `content/`, `themes/`, `static/`: the site. Build it with
  `juicer build -s . -d public`; preview with `juicer serve -s . -L`.
- `avin.hocon`, `tests/`: an Avin package whose tests compile and check every `avin` example on the
  site, one module per page. Run them with `avin test`.
- `grammars/avin.tmLanguage.json` is a copy of Avin's editor grammar,
  `editors/vscode/syntaxes/avin.tmLanguage.json` in
  [avin-lang/avin](https://github.com/avin-lang/avin); copy it again when that grammar changes.
