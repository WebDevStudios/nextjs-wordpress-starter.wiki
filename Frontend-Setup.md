# Introduction <!-- omit in toc -->

The following steps will stand up a local install of Next.js.

## Table of Contents <!-- omit in toc -->
- [Dependencies](#dependencies)
- [Install](#install)
- [Setup ENV Variables](#setup-env-variables)
  - [Copy ENV file](#copy-env-file)
- [Next Steps](#next-steps)

## Dependencies

Before you get started, make sure you have the following dependencies installed on your computer:

- [Node 14](https://nodejs.org/en/)
- [NPM 7](https://nodejs.org/en/)
- [Vercel CLI](https://vercel.com/download)

## Install

**Step 1: Clone the repo**

```bash
git clone git@github.com:WebDevStudios/nextjs-wordpress-starter.git
```

**Step 2: Change directories**

```bash
cd nextjs-wordpress-starter
```

**Step 3: Install dependencies**

```bash
npm i
```

## Setup ENV Variables

ENV variables are like constants in `wp-config.php`. They're required in order for authentication and 3rd party services to work. **There are two possible ways to set them up!**

### Copy ENV file

Copy the [sample ENV file](https://github.com/WebDevStudios/nextjs-wordpress-starter/blob/main/.env.sample), then modify it to match your credentials:

```bash
cp .env.sample .env
```

Now Next.js has what it needs to talk to 3rd party services. Learn more about the [ENV Variables](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/env-variables)

## Next Steps

Now that you have a working local. Head over the [Frontend Development Overview](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/frontend-overview) to start developing with the Next.js WordPress Starter.
