# Introduction <!-- omit in toc -->

The following steps will stand up a local install of WordPress.

## Table of Contents <!-- omit in toc -->
- [Dependencies](#dependencies)
- [Setup WordPress](#setup-wordpress)
  - [Step 1: Create a new site in Local](#step-1-create-a-new-site-in-local)
  - [Step 2: Clone the Next.js WordPress repo](#step-2-clone-the-nextjs-wordpress-repo)
  - [Step 3: Install dependencies with Composer](#step-3-install-dependencies-with-composer)
  - [Step 4: Configure `wp-config.php`](#step-4-configure-wp-configphp)
  - [Step 5: Activate the WDS Headless theme](#step-5-activate-the-wds-headless-theme)
  - [Step 6: Create Pages](#step-6-create-pages)
  - [Step 6: Set Page Options](#step-6-set-page-options)
  - [Step 7: Set Permalinks](#step-7-set-permalinks)
  - [Step 8: Set Menus](#step-8-set-menus)
- [Setup WP Search with Algolia](#setup-wp-search-with-algolia)
- [Setup Gravity Forms](#setup-gravity-forms)
- [Enable Previews](#enable-previews)
- [Next Steps](#next-steps)

## Dependencies

Before you get started, make sure you have the following dependencies installed on your computer:

- [Local WP](https://localwp.com/)
- [Composer](https://getcomposer.org/)

You will also need the following premium WordPress plugins:

- [Advanced Custom Fields Pro](https://www.advancedcustomfields.com/pro/)
- [Gravity Forms](https://www.gravityforms.com/)

## Setup WordPress

### Step 1: Create a new site in Local

Using Local's user interface, follow the instructions to create a new WordPress install.

###  Step 2: Clone the [Next.js WordPress repo](https://github.com/WebDevStudios/nextjs-starter-wordpress)

You'll need to change directories into your new WordPress install, remove `wp-content`, and clone the repo.

```bash
rm -rf wp-content && git clone git@github.com:WebDevStudios/nextjs-starter-wordpress.git wp-content
```

### Step 3: Install dependencies with Composer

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

Finally, activate all the plugins:

![screenshot](https://dl.dropbox.com/s/unljbimz3xj9oh6/Screen%20Shot%202021-02-17%20at%2010.46.28.png?dl=0)

### Step 4: Configure `wp-config.php`

The follow constant needs to be in `wp-config.php`:

```php
define('HEADLESS_FRONTEND_URL', 'http://localhost:3000/');
```

Learn more about setting up [wp-config.php](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/wp-config).

### Step 5: Activate the WDS Headless theme

`Appearance --> Themes --> WDS Headless --> Activate`

![screenshot](https://dl.dropbox.com/s/9byck2fdehyhf3e/Screen%20Shot%202021-02-17%20at%2009.32.35.png?dl=0)

### Step 6: Create Pages

You will need to create three pages:

`Pages --> Add New`

1. Homepage
2. Blog
3. 404

### Step 6: Set Page Options

Set static pages:

`Settings --> Reading --> "Your homepage displays"`

![screenshot](https://dl.dropbox.com/s/6oh0gooklogvkon/Screen%20Shot%202021-02-17%20at%2009.19.27.png?dl=0)

Set the custom 404 page:

`Additional Settings --> Custom Pages --> 404 Error Page`

![screenshot](https://dl.dropbox.com/s/jvo0go66j2pqgp1/Screen%20Shot%202021-02-17%20at%2009.21.20.png?dl=0)

You should now see your Homepage, Blog, and 404 page like so:

![screenshot](https://dl.dropbox.com/s/gm2b7lyxmuwtkq6/Screen%20Shot%202021-02-17%20at%2009.33.09.png?dl=0)

### Step 7: Set Permalinks

`Settings --> Permalinks --> Custom Structure`

The custom structure needs to be: `/blog/%postname%/`

![screenshot](https://dl.dropbox.com/s/y2q2bm5fsnx4724/Screen%20Shot%202021-02-17%20at%2009.23.05.png?dl=0)

### Step 8: Set Menus

You'll need to create at least one menu, `Primary`. Additionally, you can create a Mobile and Footer menu.

`Appearance --> Menus`

1. Menu Name: `Primary`
2. Display location: `Header Menu`
3. Click "Save Menu"
4. Add menu items as needed

![screenshot](https://dl.dropbox.com/s/pbovmfi66tkeyn8/Screen%20Shot%202021-02-17%20at%2009.24.14.png?dl=0)

## Setup WP Search with Algolia

- Coming soon.

## Setup Gravity Forms

- Coming soon.

## Enable Previews

To enable previews, you'll need both a `PREVIEW_SECRET_TOKEN` constant in `wp-config.php` and `WORDPRESS_PREVIEW_SECRET` ENV variable in the frontend `.env` file.

**The token can be any random string as long as they match in both locations!**

WordPress:
```php
// wp-config.php
define('PREVIEW_SECRET_TOKEN', 'ANY_RANDOM_STRING');
```

Next.js:
```js
// .env
WORDPRESS_PREVIEW_SECRET="ANY_RANDOM_STRING"
```

## Next Steps

Now that WordPress is ready, head on over to [Frontend Development](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/frontend-overview) to continue.
