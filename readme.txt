=== Kiro Product Template Manager ===
Contributors: uddhavshrimali
Tags: woocommerce, product templates, product page, single product page, ecommerce, product layout
Requires at least: 6.7
Tested up to: 6.9
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Create beautiful WooCommerce single product pages using ready-made templates. Assign different layouts globally, by category, or per product.

== Description ==

Kiro Product Template Manager allows store owners and developers to easily switch between professionally designed WooCommerce product page layouts without modifying theme files.

Instead of being limited to a single product page design, you can assign different templates to different products or categories.

Perfect for:

* Fashion stores
* Electronics stores
* Furniture stores
* Digital products
* Multi-vendor marketplaces
* Custom WooCommerce projects

### Features

#### Template Library

* Multiple built-in product page templates
* Modern and conversion-focused layouts
* Template preview system

#### Flexible Assignment

* Global product template
* Category-specific templates
* Product-specific templates
* Smart template priority system

#### Developer Friendly

* Hooks and filters
* Theme override support
* WooCommerce coding standards
* Translation ready

#### WooCommerce Compatible

* WooCommerce integration
* HPOS compatible
* Future-ready architecture
* Theme compatibility layer

### Template Priority

Product Template

↓

Category Template

↓

Global Template

↓

Default Template

### Developer Hooks

```php
do_action( 'kptm_before_product' );
do_action( 'kptm_after_product' );

do_action( 'kptm_before_section', $section );
do_action( 'kptm_after_section', $section );