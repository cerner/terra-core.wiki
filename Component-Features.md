## Cross-Browser Support

Components are tested in the following browsers.

| Browser                     | Version |
|-----------------------------|---------|
| Chrome & Chrome for Android | Current |
| Edge                        | Current |
| Firefox                     | Current |
| Internet Explorer           | 10 & 11 |
| Safari & Mobile Safari      | Current |

## Responsive Support
We've built our components with a mobile-first approach to media queries. The following media queries are used within our components.
* `@media screen and (min-width: 544px)`
* `@media screen and (min-width: 768px)`
* `@media screen and (min-width: 992px)`
* `@media screen and (min-width: 1216px)`
* `@media screen and (min-width: 1440px)`

## Mobile Support
This includes the following:
* Supports gestures when possible (swiping / pinching)
* Avoids using hover events
* Avoids small tap target sizes

## Internationalization (I18n) Support
This includes the following:
* Allowing space in user interfaces for translation into languages that require more characters
* Allowing the ability to set locale. This is used by terra components to set translations.

Terra supports the following locales:
* `en`
* `en-US`
* `en-GB`
* `es`
* `de`
* `fr`
* `pt`

## Translation Support
Terra provides translations in the following languages for a set of our components:
* English `en`
* English (US) `en-US`
* English (Global) `en-GB`
* Spanish `es`
* German `de`
* French `fr`
* Portuguese `pt`

The following terra components are provided with translations:
* [Terra Demographics Banner](https://www.npmjs.com/package/terra-demographics-banner)

## LTR / RTL Support
This includes the following:
* Styles for LTR / RTL directionality.