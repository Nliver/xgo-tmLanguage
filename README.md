# XGo TextMate grammar

A standalone syntax highlighting grammar for [XGo](https://github.com/goplus/xgo).

| Grammar file | File extension | Root scope |
| --- | --- | --- |
| [syntaxes/xgo.tmLanguage.json](syntaxes/xgo.tmLanguage.json) | `.xgo` | `source.xgo` |

## Using the grammar

Load the JSON file in a TextMate registry and associate `.xgo` files with
`source.xgo`. For a working `vscode-textmate` loader, see [the test tokenizer](tests/tokenizer.cjs).

For GitHub Linguist, add this repository as a grammar source in a Linguist checkout.
Set `tm_scope: source.xgo` in the XGo entry in `lib/linguist/languages.yml`.
See [Adding a language to Linguist](https://github.com/github-linguist/linguist/blob/main/CONTRIBUTING.md#adding-a-language).

## Syntax examples

```xgo
names := ["Ada", "Lin"]
for name in names {
	echo "Hi ${name}"
}
```

Inside the string, the grammar marks `name` as `variable.other.xgo` within
`meta.interpolation.xgo`. The [full greeting](tests/fixtures/greeting.xgo) also uses a lambda callback.

The grammar treats `=>` as one operator, separates the unit `ms` from the number
in `250ms`, and distinguishes postfix `!` from logical negation. The [scope tests](tests/grammar.test.cjs)
also cover keyword arguments, comprehensions, query selectors, rational literals,
decorators, overloads, and Go-style generics.

A bare name can refer to a variable or a call with no arguments. For type-aware
completion and navigation, use the [XGo language server](https://github.com/goplus/xgols).

## Testing

Use Node.js 20 or later and npm to run the token scope tests from the repository root.

```sh
npm install --no-package-lock --ignore-scripts
npm test
```

With XGo v1.8.0 on your `PATH`, run the optional suite against its bundled demos.
It checks for unexpected `invalid.*` scopes and verifies query filters, overloads, and operators.

```sh
npm run test:examples
```

## License and attribution

Original contributions use the [Apache License 2.0](LICENSE). The grammar includes
rules adapted from `goplus/vscode-xgo` and `worlpaker/go-syntax`. See the
[third-party notices](THIRD_PARTY_NOTICES.md) for the source revisions and MIT notices.
