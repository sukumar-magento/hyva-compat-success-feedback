# Mage2Expert Order Success Page Feedback Form – Hyvä Compatibility

Makes [Mage2Expert Order Success Page Feedback Form](https://magentoexpert.co.in/extensions/success-feedback.html)
work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, stored feedback, admin notifications and settings. This
module only provides the Hyvä version of the feedback form on the order success page: the base module's styles
(its Luma LESS is not loaded on Hyvä) and the form script registered for Hyvä's Content Security Policy.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Order Success Page Feedback Form](https://magentoexpert.co.in/extensions/success-feedback.html)
  (`mage2expert/module-success-feedback`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-success-feedback
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Order Success Feedback**:

- Feedback card on the order success page with the configured title and description
- 1–5 star rating with labels (Poor … Excellent), optional or required comment
- AJAX submit with loading state, "please select a rating" message and thank-you message
- Shown once per order (hidden after feedback was given)
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

On Hyvä themes the base module's template is replaced by a Hyvä version with the same markup and class
names, so any custom CSS keeps working. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
