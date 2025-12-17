# YAML (ERB) TextMate Bundle

TextMate syntax highlighting for YAML files with embedded ERB templates (`.yml.erb`, `.yaml.erb`).

## Features

- Full YAML syntax highlighting
- ERB tag recognition in all contexts (values, keys, strings, standalone lines)
- All ERB variants supported: `<%= %>`, `<% %>`, `<%# %>`, `<%- -%>`
- Multi-line ERB blocks
- Full Ruby syntax highlighting inside ERB tags

## Installation

Clone or symlink to your TextMate Bundles directory:

```bash
git clone https://github.com/brianwarsing/yaml-erb.tmbundle.git \
  ~/Library/Application\ Support/TextMate/Bundles/YAML\ \(ERB\).tmbundle
```

Then reload bundles in TextMate: **Bundles → Bundle Editor → Reload Bundles**

## File Associations

Automatically activates for:
- `*.yml.erb`
- `*.yaml.erb`

## License

MIT
