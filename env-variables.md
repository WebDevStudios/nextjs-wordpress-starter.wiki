## Table of Contents <!-- omit in toc -->
- [Introduction](#introduction)
- [.env.sample](#envsample)
- [List of ENV variables](#list-of-env-variables)

## Introduction

Next.js has robust support for ENV variables. ENV variables are for storing sensitive information like API credentials and global settings. ENV files should _not_ be checked into your git repositories. Learn more about ENV Variable support in [Next.js](https://nextjs.org/docs/basic-features/environment-variables).

## .env.sample

This project contains a sample .env file. It's recommended that you [add ENV variables to your hosting environment](https://github.com/WebDevStudios/nextjs-wordpress-starter/wiki/Frontend-Setup#pull-env-variables-from-vercel), such as Vercel and pull them down vs. maintaining a local copy.

## List of ENV variables

```text
# Tells next.js we're in development mode
VERCEL_ENV="development"
```

```text
# Allows node to work with local self-signed certificates.
NODE_TLS_REJECT_UNAUTHORIZED="0"
```

```text
# Your local WordPress URL.
LOCAL_WORDPRESS_API_URL="https://nextjswp.test/"
```

```text
# Your development WordPress URL.
DEV_WORDPRESS_API_URL="https://devwordpress.com"
```

```text
# Your staging WordPress URL.
STAGING_WORDPRESS_API_URL="https://stagingwordpress.com/"
```

```text
# Your production WordPress URL.
PROD_WORDPRESS_API_URL="https://productionwordpress.com/"
```

```text
# This needs to match PREVIEW_SECRET_TOKEN constant in wp-config.php. It can be any random string.
WORDPRESS_PREVIEW_SECRET="ANY_RANDOM_STRING_SEE_README"
```

```text
# Your WordPress username.
WORDPRESS_APPLICATION_USERNAME="YOUR_WORDPRESS_USERNAME"
```

```text
# Your WordPress application password. Requires WordPress 5.6 and above. See https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/
WORDPRESS_APPLICATION_PASSWORD="YOUR_GENERATED_APPLICATION_PASSWORD"
```

```text
# Your Algolia index name.
NEXT_PUBLIC_LOCAL_ALGOLIA_INDEX_NAME="YOUR_ALGOLIA_INDEX_NAME"
```

```text
# Your Algolia application ID.
NEXT_PUBLIC_ALGOLIA_APPLICATION_ID="YOUR_ALGOLIA_APP_ID"
```

```text
# Your Algolia search only key.
NEXT_PUBLIC_ALGOLIA_SEARCH_ONLY_KEY="YOUR_ALGOLIA_SEARCH_ONLY_KEY"
```
