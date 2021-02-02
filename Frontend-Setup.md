## Table of Contents <!-- omit in toc -->
- [Introduction](#introduction)
- [Dependencies](#dependencies)
- [Install](#install)
- [Setup ENV Variables](#setup-env-variables)
  - [Copy ENV file](#copy-env-file)
  - [Pull ENV Variables from Vercel](#pull-env-variables-from-vercel)
- [Next Steps](#next-steps)

## Introduction

The following steps will stand up a local install of Next.js.

## Dependencies

Before you get started, make sure you have the following dependencies installed on your computer:

- [Node 12](https://nodejs.org/en/)
- [Yarn](https://yarnpkg.com/) or [NPM 6](https://nodejs.org/en/)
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
yarn
```

## Setup ENV Variables

ENV variables are like constants in `wp-config.php`. They're required in order for authentication and 3rd party services to work. **There are two possible ways to set them up!**

### Copy ENV file

Copy the [sample ENV file](https://github.com/WebDevStudios/nextjs-wordpress-starter/blob/staging/.env.sample), then modify it to match your credentials:

```bash
cp .env.sample .env
```

### Pull ENV Variables from Vercel

The preferred workflow is to add ENV variables to Vercel, then pull them down. If you plan on hosting with Vercel, you'll need to do this step anyway.

**Step 1: Add ENV vars to Vercel**

Go to:

```text
Your Project --> Settings --> Environment Variables
```

![vercel settings](https://dl.dropbox.com/s/7ljvynnez0c5q8y/Screen%20Shot%202021-01-29%20at%2014.07.58.png?dl=0)

**Step 2: Install the [Vercel CLI](https://vercel.com/download)**

```bash
npm i -g vercel
```

**Step 3: Initialize Vercel**

Answer the questions in the command line when prompted.

```bash
vercel init
```

**Step 4: Pull down the ENV variables**

```bash
vercel env pull
```

Now Next.js has what it needs to talk to 3rd party services. Learn more about the [ENV Variables](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/env-variables)

## Next Steps

Head over the [Backend Setup](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/Backend-Setup) docs to continue on with the project setup.
