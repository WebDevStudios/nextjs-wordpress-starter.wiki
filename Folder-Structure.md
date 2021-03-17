# Introduction <!-- omit in toc -->

This describes the folder layout of the Next.js WordPress starter. For more
on how a Next.js project is set up, [the Next.js documentation][njsd] is
a great place to start.

[njsd]: https://nextjs.org/docs/getting-started

## Table of Contents <!-- omit in toc -->

## `pages` and `public`

These are the folders essential to Next.js. The `public` folder contains
static files meant to be copied directly to the deployed server. The
`pages` folder contains files that are processed by Next.js according
to their name.

On the surface level, `index.js` will correspond to `/` in the deployed
website, `search.js` to `/search`, and so on. Files in brackets, such
as `[slug].js`, are dynamically interpreted by Next.js. For example,
a post titled "Example post" will be mapped by `/blog/[[slug]].js`
to `/blog/example-post` in the finished website.

## `components`

This folder contains the various React components that make up the
website. They are organized into folders based on their complexity:

1. `atoms`
2. `molecules`
3. `organisms`

Of the remaining folders, `documentation` contains information for
Storybook. The `common` folder contains components that define the
general structure of pages.

Finally, the `blocks` folder contains the components directly
responsible for displaying individual blocks from the WordPress
Block Editor. They are organized by the source of the block.

## `functions`

This folder contains useful functions for the frontend. Of note:

- `displayBlock.js` handles which Component will display for which block
- `formatBlockData.js` handles the initial processing of the blockJSON

## `lib`

