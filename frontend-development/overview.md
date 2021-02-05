# Frontend Development Overview

## First Steps

Follow the steps in the README to get everything set up. Here is a quick overview of what needs to be done.

1. **Clone the repo**

    ```bash
    git clone git@github.com:WebDevStudios/nextjs-wordpress-starter.git
    ```

2. **Install Dependencies**

    ```bash
    cd nextjs-wordpress-starter
    ```

    ```bash
    yarn
    ```

3. [**Install ENV Variables**](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/frontend-development/env-variables)

4. Import the Local `.zip` and configure `wp-config.php` by adding:

    ```php
    define('HEADLESS_FRONTEND_URL', 'http://localhost:3000/');
    define('PREVIEW_SECRET_TOKEN', 'ANY_RANDOM_STRING');
    ```

5. Start the site in Local

## Available Commands

```bash
yarn dev
```

* Run the frontend for development. Make sure the WordPress site is running in Local first.

```bash
yarn storybook
```

* Run storybook to test your components.

```bash
yarn lint
```

* Format code with prettier, lint your js with `eslint`, lint CSS Modules with `stylelint`.