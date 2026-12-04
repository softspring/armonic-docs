---
title: "Install Armonic in a Sylius Project"
description: "Step-by-step guide to install Sylius and integrate Armonic CMS bundles."
next: "configuration"
related:
    - "bundles/cms-bundle/sections"
    - "bundles/cms-bundle/getting-started"
    - "build-a-small-website"
    - "configure-database"
---

# Install Armonic in Sylius {#install-sylius-project}

Armonic provides an integration package for editorial pages alongside a Sylius shop. The `softspring/cms-sylius-bundle` package adds the CMS and media administration to the Sylius admin.

The integration supports two admin interfaces:

| Sylius version | Admin interface | CMS admin templates |
|---|---|---|
| 1.x | Semantic UI and template events | Semantic UI overrides in `templates/bundles/` |
| 2.x | Bootstrap 5 (Tabler) and Twig Hooks | Sylius 2 layout in `templates/sylius2/bundles/`, around the Bootstrap 5 CMS pages |

The bundle detects the Sylius version when the container is built and registers the matching templates. The detected value is in the `sfs_cms_sylius.admin_ui` parameter (`sylius1` or `sylius2`) and in the `sfs_cms_sylius_bundle.admin_ui` Twig global. With the Sylius 2 admin, the bundle also sets the `sfs_components_theme` Twig global to `bootstrap5`.

Start with a working Sylius installation and administrator account. If you need a new shop, install a compatible `sylius/sylius-standard` project and follow [Sylius' installation instructions](https://docs.sylius.com/getting-started-with-sylius). Complete its database installation before adding the CMS.

## 1. Check the database and frontend tools {#configure-database}

Keep the database engine used by the shop. For example, choose one connection in `.env.local`:

**MySQL:**

```dotenv
DATABASE_URL="mysql://app:app_password@127.0.0.1:33061/sylius?serverVersion=8.4&charset=utf8mb4"
```

**PostgreSQL:**

```dotenv
DATABASE_URL="postgresql://app:app_password@127.0.0.1:54321/sylius?serverVersion=17&charset=utf8"
```

Adjust the database name, credentials, and server version. The local services and PHP drivers are described in [Configure MySQL or PostgreSQL](configure-database.md). Keep the Doctrine mappings and identity generation strategy supplied by your Sylius version.

Use a Node.js version supported by the installed Sylius template. The Sylius 2.3 template used here requires `^22.13.0` or `>=24.0`. This guide uses npm; keep the project's existing package manager and lockfile if it uses Yarn instead.

## 2. Install the CMS packages {#install-armonic}

Configure the Softspring Flex endpoint, then install the matching development line:

```bash
composer config --json extra.symfony.endpoint '["https://api.github.com/repos/softspring/recipes/contents/index.json", "flex://defaults"]'
composer config minimum-stability dev
composer config prefer-stable true
composer require softspring/cms-bundle:6.1.*@dev softspring/cms-sylius-bundle:6.1.*@dev softspring/collection-form-type:6.1.*@dev -W
```

Accept and review the Flex recipes. Check that `config/bundles.php` registers the integration, the collection assets bundle and the time-ago bundle; add these entries if missing:

```php
Softspring\CmsSyliusBundle\SfsCmsSyliusBundle::class => ['all' => true],
Softspring\Component\CollectionFormType\SfsCollectionFormTypeBundle::class => ['all' => true],
Softspring\TimeAgoBundle\SfsTimeAgoBundle::class => ['all' => true],
```

The media administration uses the `time_ago` Twig filter of `softspring/time-ago-bundle`. Without this bundle, the media list fails with `Unknown "time_ago" filter`.

The integration adds CMS menu entries automatically. Do not duplicate them in a separate hand-built sidebar configuration.

## 3. Keep Sylius migration ordering {#migration-ordering}

Sylius uses dependency-aware migration ordering. The generic Softspring comparator recipe must not replace that ordering.

If Flex creates `config/packages/sfs_doctrine_migrations.yaml` with a `Doctrine\Migrations\Version\Comparator` override, remove that override and its unused service definition from the application. Keep the existing Sylius migration configuration.

Add the CMS dependency on media to the existing Sylius migration graph:

<!-- config-tabs:start -->

```yaml
# config/packages/sylius_labs_doctrine_migrations_extra.yaml
sylius_labs_doctrine_migrations_extra:
    migrations:
        'Softspring\MediaBundle\Migrations': ~
        'Softspring\CmsBundle\Migrations': ['Softspring\MediaBundle\Migrations']
```

```php
<?php

// config/packages/sylius_labs_doctrine_migrations_extra.php
namespace Symfony\Component\DependencyInjection\Loader\Configurator;

return static function (ContainerConfigurator $container): void {
    $container->extension('sylius_labs_doctrine_migrations_extra', [
        'migrations' => [
            'Softspring\\MediaBundle\\Migrations' => null,
            'Softspring\\CmsBundle\\Migrations' => ['Softspring\\MediaBundle\\Migrations'],
        ],
    ]);
};
```

<!-- config-tabs:end -->

The media schema must exist before CMS migrations add media relationships. This is separate from migration version numbers inside each namespace. Keep the application's existing `App\Migrations` and plugin dependencies in this graph.

## 4. Configure routes and permissions {#admin-routes}

The CMS Flex recipe creates `config/routes/admin/sfs_cms.yaml` and imports it under `/admin/cms`. Keep one import for each route set. If you use the combined CMS admin routing file, do not also import the same media admin routes through another file.

For a manual route setup, the combined bundle resource is:

<!-- config-tabs:start -->

```yaml
# config/routes/sfs_cms.yaml
sfs_cms_admin:
    resource: '@SfsCmsBundle/config/routing/admin.yaml'
    prefix: /admin/cms
```

```php
<?php

// config/routes/sfs_cms.php
namespace Symfony\Component\Routing\Loader\Configurator;

return static function (RoutingConfigurator $routes): void {
    $routes->import('@SfsCmsBundle/config/routing/admin.yaml')->prefix('/admin/cms');
};
```

<!-- config-tabs:end -->

The standard Sylius administrator role is `ROLE_ADMINISTRATION_ACCESS`. Add the CMS permissions to the role your administrators actually have, merging with its existing hierarchy:

<!-- config-tabs:start -->

```yaml
# config/packages/sfs_cms.yaml
imports:
    - { resource: '@SfsCmsBundle/config/security/admin_role_hierarchy.yaml' }
    - { resource: '@SfsMediaBundle/config/security/admin_role_hierarchy.yaml' }
security:
    role_hierarchy:
        ROLE_ADMINISTRATION_ACCESS:
            - ROLE_SFS_MEDIA_ADMIN_MEDIAS_RW
            - ROLE_SFS_CMS_ADMIN_BLOCKS_RW
            - ROLE_SFS_CMS_ADMIN_CONTENTS_RW
            - ROLE_SFS_CMS_ADMIN_ROUTES_RW
            - ROLE_SFS_CMS_ADMIN_MENUS_RW
            - ROLE_SFS_CMS_ADMIN_SITES_RO
sfs_cms:
    site:
        throw_not_found: false
```

```php
<?php

// config/packages/sfs_cms.php
namespace Symfony\Component\DependencyInjection\Loader\Configurator;

return static function (ContainerConfigurator $container): void {
    $container->import('@SfsCmsBundle/config/security/admin_role_hierarchy.yaml');

    $container->import('@SfsMediaBundle/config/security/admin_role_hierarchy.yaml');

    $container->extension('security', [
        'role_hierarchy' => [
            'ROLE_ADMINISTRATION_ACCESS' => [
                'ROLE_SFS_MEDIA_ADMIN_MEDIAS_RW',
                'ROLE_SFS_CMS_ADMIN_BLOCKS_RW',
                'ROLE_SFS_CMS_ADMIN_CONTENTS_RW',
                'ROLE_SFS_CMS_ADMIN_ROUTES_RW',
                'ROLE_SFS_CMS_ADMIN_MENUS_RW',
                'ROLE_SFS_CMS_ADMIN_SITES_RO',
            ],
        ],
    ]);

    $container->extension('sfs_cms', ['site' => ['throw_not_found' => false]]);
};
```

<!-- config-tabs:end -->

This example gives shop administrators CMS editing privileges. Use narrower roles when editorial staff should have fewer actions. Keep `throw_not_found: false` so requests outside CMS sites can continue through the shop.

## 5. Run migrations and prepare a site {#sylius-install}

After reviewing the configuration:

```bash
php bin/console cache:clear
php bin/console doctrine:migrations:sync-metadata-storage -n
php bin/console doctrine:migrations:migrate -n
```

Create or adapt `cms/sites/default/config.yaml` for a locale enabled in the shop. For a local HTTP example:

```yaml
site:
    allowed_content_types: ['page']
    locales: ['en_US']
    default_locale: en_US
    https_redirect: false
    paths:
        - { path: '/en_US/', locale: en_US, trailing_slash_on_root: true }
```

Keep editorial page paths distinct from existing shop routes. Configure the deployed host and HTTPS behavior before using the site outside local development.

## 6. Add the CMS admin assets {#admin-assets}

The CMS admin layout loads the Encore entry `admin-entry-cms` when it exists. On Sylius 1, it also loads `admin-entry-cms-content` on the content editor pages.

With the Sylius 2 admin, create one entry with the standard CMS admin scripts. The Sylius 2 admin uses Bootstrap 5, so the integration uses the same scripts as a standalone Armonic admin:

```js
// assets/admin/cms/entry-cms.js
// Base URL for the TinyMCE files copied by the build.
window.sfs_cms_tinymce_base_url = '/build/app/admin/tinymce';

import '@softspring/cms-bundle/scripts/admin-cms';
import '@softspring/cms-sections-plugin/scripts/admin-cms';
import '@softspring/cms-translation-plugin/scripts/admin-translations';
import '@softspring/cms-module-collection/modules';
import '@softspring/translatable-bundle/scripts/auto-translate';

import '@softspring/cms-bundle/styles/admin-cms.scss';
import '@softspring/media-bundle/styles/media-type.scss';
```

Import only the plugins that the application installs. The CMS scripts import each other with the `@softspring/<package>/...` prefix. Resolve this prefix to the `assets/` directory of each Composer package, for example with Webpack aliases:

```js
// webpack.config.mjs, in the application admin build
Encore.addAliases(Object.fromEntries(
    ['cms-bundle', 'cms-sections-plugin', 'cms-translation-plugin', 'cms-module-collection', 'media-bundle', 'translatable-bundle', 'collection-form-type', 'polymorphic-form-type']
        .map((name) => [`@softspring/${name}`, path.resolve(__dirname, `vendor/softspring/${name}/assets`)])
));
```

A symbolic link from `node_modules/@softspring/<package>` to `vendor/softspring/<package>/assets` also works. Add the entry and copy the TinyMCE files in the admin build of the application:

```js
// webpack.config.mjs, in the application admin build
Encore
    .addEntry('admin-entry-cms', './assets/admin/cms/entry-cms.js')
    .copyFiles({ from: './node_modules/tinymce', to: 'tinymce/[path][name].[ext]', pattern: /\.(js|css|json)$/ })
;
```

The layout looks for the entry in the Encore build named `admin`. The Sylius 2.3 template puts the application admin entries in the `app.admin` build. In that case, set the build name in a Twig global:

<!-- config-tabs:start -->

```yaml
# config/packages/twig.yaml
twig:
    globals:
        sfs_cms_sylius_encore_build: 'app.admin'
```

```php
<?php

// config/packages/twig.php
namespace Symfony\Component\DependencyInjection\Loader\Configurator;

return static function (ContainerConfigurator $container): void {
    $container->extension('twig', [
        'globals' => [
            'sfs_cms_sylius_encore_build' => 'app.admin',
        ],
    ]);
};
```

<!-- config-tabs:end -->

The Sylius 2 admin exposes its Bootstrap instance as `window.bootstrap`. The CMS scripts use that instance and do not load a second copy. A second copy registers the Bootstrap data API again: modals open twice or keep their backdrop.

On Sylius 1, keep the entries that the application already has. The scripts of `softspring/cms-sylius-bundle` (`@softspring/cms-sylius-bundle/scripts/admin-cms` and `admin-cms-content-edit`) are a reduced set for the Semantic UI admin. You can also import `@softspring/cms-bundle/scripts/admin-cms` there when the admin loads the Bootstrap 5 styles of the CMS.

The content editor and the media selector need the npm packages that `softspring/cms-bundle` declares: `bootstrap`, `tinymce` and `jsondiffpatch`. The versions diff page loads `jsondiffpatch` only when it opens, but Webpack Encore needs the package to build the entry.

## 7. Build and open the admin {#install-assets}

```bash
npm install
npm run build
php bin/console cache:clear
symfony server:start -d
```

Open the URL printed by Symfony CLI and sign in through **`/admin/login`** using your existing Sylius administrator. The example imports register CMS pages under **`/admin/cms/pages/`**. The **CMS** group of the admin sidebar links to pages, routes, blocks, menus and media.

With the Sylius 2 admin, the menu uses Tabler icons. The bundle converts the Semantic UI icon names it knows. To set the icon of a content type, use a Tabler name in its configuration, for example `meta.sylius.icon: 'tabler:cube'`.


Create a page, open its content editor, add a module, and preview the result. Then [configure layouts and modules](../configuration/overview.md) for the editorial pages your shop needs.

## Integration troubleshooting {#troubleshooting}

### Twig reports a duplicate StringLoaderExtension {#duplicate-string-loader}

The Sylius 2 admin registers `Twig\Extension\StringLoaderExtension`. From `softspring/cms-bundle` 6.1, the CMS does not register its own copy when another service registers it. With an older CMS version, merge this definition into the existing `services` configuration:

<!-- config-tabs:start -->

```yaml
# config/services.yaml
services:
    sfs_cms.twig.extension.loader:
        class: Twig\Extension\StringLoaderExtension
        autoconfigure: false
```

```php
<?php

// config/services.php
namespace Symfony\Component\DependencyInjection\Loader\Configurator;

return static function (ContainerConfigurator $container): void {
    $services = $container->services();

    $services->set('sfs_cms.twig.extension.loader', \Twig\Extension\StringLoaderExtension::class)
        ->autoconfigure(false);
};
```

<!-- config-tabs:end -->

### Frontend build cannot find LoaderDependency {#webpack-loader-dependency}

With Encore 4 and the affected Stimulus loader, the compatible Webpack version used in the test project is `5.105.4`:

```bash
npm install --save-dev --save-exact webpack@5.105.4
npm run build
```

Recheck this pin when updating Encore or the Sylius frontend template. Do not patch templates or JavaScript directly inside `vendor/`; install an integration version compatible with the Sylius admin UI you use.
