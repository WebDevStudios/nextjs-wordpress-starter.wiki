# Introduction

One of the challenges of using a JAMStack frontend is having to run a build after every content update. Some frameworks are prone to long builds times, which can be frustrating when getting content published quickly is part of your business model.

Our starter solves this challenge by leveraging *Incremental Static Regeneration* (ISR), a key feature [built into Next.js](https://nextjs.org/docs/basic-features/data-fetching#incremental-static-regeneration). ISR allows the starter update existing pages by re-rendering them in the background as traffic comes in.

**In plain English, you can publish and update content in WordPress-- and those changes will reflect on the frontend almost instantly. No builds required.**
