The [terra-i18n-plugin package](https://github.com/cerner/terra-core/tree/master/packages/terra-i18n-plugin) contains the `I18nAggregatorPlugin` which is a webpack plugin used to guarantee that all UI translations generated from different components are saved in one place.

The `I18nAggregatorPlugin` does this by searching for translation files in the `translations` directory of each component listed as a dependency within  `package.json`. For each supported locale, the plugin extracts the message-translation pairs from the translation file for each component and aggregates them into a single translation file. Once compiled, the aggregated translation files are placed into an `aggregated-translations` directory that can then be loaded by the `I18nProvider` in [terra-i18n](https://github.com/cerner/terra-core/tree/master/packages/terra-i18n).

**Note**: The plugin only considers the translation files that match the supported locale configuration.

### How to resolve the `en.js` path?
To resolve all translated file path in the `aggregated-translations` directory, please add following config into `webpack.config`.
```javascript
 resolve: {
    extensions: ['.js', '.jsx'],
    modules: [path.resolve(__dirname, 'aggregated-translations'), 'node_modules'],
```
Example in terra-site in this [link](https://github.com/cerner/terra-core/blob/master/packages/terra-site/webpack.config.js#L97).

### How to add the I18nAggregatorPlugin
In the webpack config file, add the `I18nAggregatorPlugin` to the plugin property. Then supply the plugin with the following:
* `baseDirectory`: the desired directory to create the `aggregated-translations` directory in.
* `supportedLocales`: the array of locale codes the plugin uses to search for translation files that get compiled into a single file.

```javascript
plugins: [
    new I18nAggregatorPlugin({
      baseDirectory: 'terra-site',
      supportedLocales: ['en', 'es'],
    }),
  ],
```

An full example can be found [here](https://github.com/cerner/terra-core/blob/master/packages/terra-site/webpack.config.js#L89-L92).

### How to Create Translation Files
To create translations for a component, create a `translations` folder within your component package. Then for each supported locale, create a JSON file using the local code as the file name. Supply the JSON with key-value pairs such that the key is the message name and the value is the message translation.
Consider the following translation files for English and Spanish:

File name is `en.json` and the file format is:
```javascript
{
  "Terra.button.submit": "Submit",
  "Terra.button.open": "Open",
  "Terra.button.close": "Close"
}
```

File name is `es.json` and the file format is:
```javascript
{
  "Terra.button.submit": "Enviar",
  "Terra.button.open": "Iniciar",
  "Terra.button.close": "Cerrar"
}
```

**Note**: Translation keys will need to be unique to the component-the `I18nAggregatorPlugin` only adds messages to single translation file and it does not check for existing keys. Thus, it is recommend to namespace the keys with the component name in which the translations are contained.

### End Result
The follow is a example of an aggregated translation file created by the `I18nAggregatorPlugin`:
Consider the two component dependencies, `Button` and `SearchBar`, and the `supportedLocales = ['en']`.

The `Button` translation file `en.json` contains:
```javascript
{
  "Terra.Button.submit": "Submit",
  "Terra.Button.open": "Open",
  "Terra.Button.close": "Close"
}
```

and the `SearchBar` translation file `en.json` contains:
```javascript
{
  "Terra.SearchBar.search": "Search",
  "Terra.SearchBar.filter": "Filter"
}
```

Thus, the resulted aggregated translation file `en.json` contains:
```javascript
{
  "Terra.Button.submit": "Submit",
  "Terra.Button.open": "Open",
  "Terra.Button.close": "Close",
  "Terra.SearchBar.search": "Search",
  "Terra.SearchBar.filter": "Filter"
}
```
