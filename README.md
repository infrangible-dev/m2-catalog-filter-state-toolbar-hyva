# Infrangible Catalog Filter State Toolbar Hyvä

Shows the applied filters of `infrangible/m2-catalog-filter-state-toolbar` above the product list as cards with a
remove icon in stores with a Hyvä theme, and hides them in the sidebar.

## How it works

- Layout changes are in `hyva_` layout handles, so stores with other themes in the same installation are not affected.
- The styles are plain CSS for Tailwind CSS 3 (Hyvä 1.3) and 4 (Hyvä 1.4 and newer).

## Configuration

The module has no settings of its own, it uses the ones of `infrangible/m2-catalog-filter-state-toolbar`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-catalog-filter-state-toolbar` 2.0

## Installation

```bash
composer require infrangible/m2-catalog-filter-state-toolbar-hyva
bin/magento module:enable Infrangible_CatalogFilterStateToolbarHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Catalog Filter State Toolbar Hyvä is licensed under the MIT License - see the LICENSE file for details.
