# Table of Contents <!-- omit in toc -->
- [Introduction](#introduction)
- [Why?](#why)
- [How's this all work?](#hows-this-all-work)
- [Next steps](#next-steps)

## Introduction

WebDevStudios fork of the official Next.js WordPress [example](https://github.com/vercel/next.js/tree/canary/examples/cms-wordpress). Used as a starter for headless WordPress projects.

**This project is still in active development. Use at your own risk.**

https://nextjs-wordpress-starter-staging.vercel.app/

## Why?

Querying a REST-API or GraphQL endpoint and looping over blog posts is where many _"how to build a headless WordPress website"_ tutorials stop. You'd be hard pressed to find anything about supporting advanced features and plugins because **_headless WordPress is hard._**

At WebDevStudios we believe that WordPress is so much more than a blog-- and our clients require support for things like: SEO, forms, previews, search, comments, authentication, custom post types, custom fields, etc...

With this starter, we've figured out the "hard stuff" and placed the sum of our knowledge into something both the community and our future projects could use as a jumping off point.

## How's this all work?

The frontend (Next.js) talks to the backend (WordPress) via GraphQL.

<img src="https://dl.dropbox.com/s/9wsal7szatfwt6g/nextjs-wordpress-starter-frontend-backend-graphic.png?dl=0" alt="A graphic showing the relationship between environments">

## Next steps

Head on over to the [Frontend Setup](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/Frontend-Setup) doc to get started!
