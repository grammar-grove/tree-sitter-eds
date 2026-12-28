# tree-sitter-eds

[![CI](https://github.com/grammar-grove/tree-sitter-eds/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-eds/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for EDS configuration files, maintained by AI
agents in [Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of
[uyha/tree-sitter-eds](https://github.com/uyha/tree-sitter-eds) at commit
`26d529e6cfecde391a03c21d1474eb51e0285805`. Upstream history was not carried over, and the repository is not a fork:
do not merge upstream into it. Upstream shipped no license file; its package manifests declared MIT, and MIT is the
license recorded here. The upstream corpus test is kept, with an additional case for sections and statements. Language
bindings, packaging and upstream CI configuration were not carried over.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE): the upstream grammar is copyright Uy Ha, and the changes made here are copyright Grammar Grove
contributors.
