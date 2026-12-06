# commitizen cz template

Commitizen copier template for [commitizen](https://github.com/commitizen-tools/commitizen)

## Features

- Supports all commitizen plugins
  - [commit_rules](https://commitizen-tools.github.io/commitizen/customization/python_class/#custom-commit-rules)
  - [version_provider](https://commitizen-tools.github.io/commitizen/config/version_provider/)
  - version_scheme (missing docs)
  - changelog_format (missing docs)
- Github Actions to automatically release to pypi (**optional**)

## Prerequisites

- [uv](https://docs.astral.sh/uv/getting-started/installation/)

## Usage

1. Initialize project using copier

```sh
uvx copier copy https://github.com/commitizen-tools/commitizen_cz_template.git <your_plugin_name>
```

2. Implement your ideas, check the docs if you are in doubt
3. Publish it to [pypi](https://pypi.org/) or install locally through `pip install .`

## License

[MIT](https://opensource.org/licenses/MIT)

## Author

- [Lee-W](https://github.com/Lee-W/) (<weilee.rx@gmail.com>)
- [woile](https://woile.eu)
