# Introduction

One of the challenges of using a JAMStack frontend is having to run a build after every content update. Some frameworks are prone to long builds times; which can be frustrating!

Our starter solves this challenge by leveraging *Incremental Static Regeneration* (ISR), a key feature [baked into Next.js](https://nextjs.org/docs/basic-features/data-fetching#incremental-static-regeneration).

ISR allows the frontend to update pages by re-rendering them in the background as traffic comes in.

**The bottom line:** you can publish and update content in WordPress and those updates will display on the frontend *almost instantly!*
