# Table of Contents <!-- omit in toc -->
- [Introduction](#introduction)
- [Dependencies](#dependencies)
- [Install](#install)
- [Enable Previews](#enable-previews)

## Introduction

The following steps will stand up a local install of WordPress.

## Dependencies

Before you get started, make sure you have the following dependency installed on your computer:

- [Local WP](https://localwp.com/)

## Install

**Step 1: Download the Local WP export**

- [nextjs-wp.zip (187MB)](https://drive.google.com/file/d/1Itihp6_XZ6r7QoJUPwkHUuVbPtXNomzL/view?usp=sharing)

**Step 2: Import the .zip**

- https://localwp.com/help-docs/getting-started/how-to-import-a-wordpress-site-into-local/

**Step 3: Configure `wp-config.php`**

The follow constants needs to be in `wp-config.php`:

```php
define('HEADLESS_FRONTEND_URL', 'http://localhost:3000/');
define('PREVIEW_SECRET_TOKEN', 'ANY_RANDOM_STRING');
```

Learn more about setting up [wp-config.php](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/wp-config)

**Step 4: Start the `nextjs-wp` site**

## Enable Previews

To enable previews, you'll need both a `PREVIEW_SECRET_TOKEN` constant in `wp-config.php` and `WORDPRESS_PREVIEW_SECRET` ENV variable in `.env`.

The token can be any random string as long as they match.
