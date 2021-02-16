# Introduction <!-- omit in toc -->

The following steps will stand up a local install of WordPress.

## Table of Contents <!-- omit in toc -->
- [Dependencies](#dependencies)
- [Install](#install)
- [Enable Previews](#enable-previews)

## Dependencies

Before you get started, make sure you have the following dependencies installed on your computer:

- [Local WP](https://localwp.com/)
- [Composer](https://getcomposer.org/)

## Install

**Step 1: Create a new site in Local**

Using Local's user interface, follow the instructions to create a new WordPress install.

**Step 2: Clone the [Next.js WordPress repo](https://github.com/WebDevStudios/nextjs-starter-wordpress)**

You'll need to change directories into your new WordPress install, remove `wp-content`, and clone the repo.

```bash
rm -rf wp-content && git clone git@github.com:WebDevStudios/nextjs-starter-wordpress.git wp-content
```

**Step 3: Install dependencies with Composer**

This will bring in all the WordPress plugins needed to make WordPress work as a headless CMS.

```bash
cd wp-content
```

Because WDS relies heavy on commercial plugins like ACF Pro and Gravity Forms, we have split the installation in two, one for WDS:

```bash
composer install
```

And one for the general public:

```bash
COMPOSER=composer-public.json composer install
```

Members of the public can use all normal composer commands, but they all must be prefixed with `COMPOSER=composer-public.json`. Functionality for ACF and GravityForms will be reduced or absent.

Learn more about [working with Composer](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/manage-plugins-with-composer).

**Step 4: Configure `wp-config.php`**

The follow constants needs to be in `wp-config.php`:

```php
define('HEADLESS_FRONTEND_URL', 'http://localhost:3000/');
define('PREVIEW_SECRET_TOKEN', 'ANY_RANDOM_STRING');
```

Learn more about setting up [wp-config.php](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/wp-config).

## Enable Previews

To enable previews, you'll need both a `PREVIEW_SECRET_TOKEN` constant in `wp-config.php` and `WORDPRESS_PREVIEW_SECRET` ENV variable in `.env`.

The token can be any random string as long as they match.
