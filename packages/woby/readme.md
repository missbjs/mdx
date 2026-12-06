# @mdx-js/woby

[![Build][build-badge]][build]
[![Coverage][coverage-badge]][coverage]
[![Downloads][downloads-badge]][downloads]
[![Size][size-badge]][size]
[![Sponsors][sponsors-badge]][collective]
[![Backers][backers-badge]][collective]
[![Chat][chat-badge]][chat]

Woby context for MDX.

<!-- Old name: `@mdx-js/woby`. -->

## Contents

*   [What is this?](#what-is-this)
*   [When should I use this?](#when-should-i-use-this)
*   [Install](#install)
*   [Use](#use)
*   [API](#api)
    *   [`MDXProvider(props?)`](#mdxproviderprops)
    *   [`useMDXComponents(components?)`](#usemdxcomponentscomponents)
    *   [`mergeComponents(currentComponents, newComponents)`](#mergecomponentscurrentcomponents-newcomponents)
*   [Types](#types)
*   [Compatibility](#compatibility)
*   [Security](#security)
*   [Related](#related)
*   [Contribute](#contribute)
*   [License](#license)

## What is this?

This package is a Woby context provider and consumer for MDX components.

## When should I use this?

This package is used when you want to customize the components used in MDX content when using Woby.

## Install

This package is [ESM only][mdx-esm].
In Node.js (version 16+), install with [npm][]:

```sh
npm install @mdx-js/woby
```

## Use

```jsx
import {MDXProvider} from '@mdx-js/woby'

const customComponents = {
  h1: props => <h1 style={{color: 'tomato'}} {...props} />
}

<MDXProvider components={customComponents}>
  <Content />
</MDXProvider>
```

## API

This package exports the identifiers [`MDXProvider`][api-mdxprovider] and
[`useMDXComponents`][api-usemdxcomponents].
There is no default export.

### `MDXProvider(props?)`

Context provider for MDX components.

##### `props`

Configuration (`MDXProviderProps`).

###### `props.components`

Additional components to use (`MDXComponents` or `MergeComponents`, optional).

###### `props.disableParentContext`

Turn off outer component context (default: `false`).

###### `props.children`

Children (optional).

### `useMDXComponents(components?)`

Get current components from the MDX Context.

##### `components`

Additional components to use or a function that creates them (optional).

### `mergeComponents(currentComponents, newComponents)`

> 👉 **Note**: this function is not exported by `@mdx-js/woby`.

Merge two component collections together.

##### `currentComponents`

Current components from the context.

##### `newComponents`

Additional components.

## Types

This package is fully typed with [TypeScript][].
It exports the additional types `MDXComponents`, `MergeComponents`, and
`MDXProviderProps`.

## Compatibility

This package is at least compatible with all maintained versions of Node.js.
As of now, that is Node.js 16 and later.

## Security

This package is safe.

## Related

*   [`mdx-js/mdx`](https://github.com/mdx-js/mdx)
    — MDX compiler
*   [`@mdx-js/react`](https://github.com/mdx-js/mdx/tree/main/packages/react)
    — React context for MDX

## Contribute

See [`contributing.md`][contributing] in [`mdx-js/.github`][health] for ways to
get started.
See [`support.md`][support] for ways to get help.

This project has a [code of conduct][coc].
By interacting with this repository, organization, or community you agree to
abide by its terms.

## License

[MIT][] © [Compositor][] and [Vercel][]

[build-badge]: https://github.com/mdx-js/mdx/workflows/main/badge.svg

[build]: https://github.com/mdx-js/mdx/actions

[coverage-badge]: https://img.shields.io/codecov/c/github/mdx-js/mdx.svg

[coverage]: https://codecov.io/github/mdx-js/mdx

[downloads-badge]: https://img.shields.io/npm/dm/@mdx-js/woby.svg

[downloads]: https://www.npmjs.com/package/@mdx-js/woby

[size-badge]: https://img.shields.io/bundlejs/size/@mdx-js/woby

[size]: https://bundlejs.com/?q=@mdx-js/woby

[sponsors-badge]: https://opencollective.com/unified/sponsors/badge.svg

[backers-badge]: https://opencollective.com/unified/backers/badge.svg

[collective]: https://opencollective.com/unified

[chat-badge]: https://img.shields.io/badge/chat-discussions-success.svg

[chat]: https://github.com/mdx-js/mdx/discussions

[mdx-esm]: https://mdxjs.com/guides/esm/

[npm]: https://docs.npmjs.com/cli/install

[typescript]: https://www.typescriptlang.org

[contributing]: https://github.com/mdx-js/.github/blob/main/contributing.md

[health]: https://github.com/mdx-js/.github

[support]: https://github.com/mdx-js/.github/blob/main/support.md

[coc]: https://github.com/mdx-js/.github/blob/main/code-of-conduct.md

[mit]: license

[compositor]: https://compositor.io

[vercel]: https://vercel.com

[api-mdxprovider]: #mdxproviderprops

[api-usemdxcomponents]: #usemdxcomponentscomponents