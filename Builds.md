# Introduction

One of the challenges of using a JAMStack frontend is long builds times. Our starter solves this challenge by leveraging Incremental Static Regeneration (ISR), a key feature [built into Next.js](https://nextjs.org/docs/basic-features/data-fetching#incremental-static-regeneration). ISR allows the starter update existing pages by re-rendering them in the background as traffic comes in.

This means you can update content in WordPress and those changes will reflect on the frontend within minutes. No builds required.
