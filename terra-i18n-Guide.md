  * [terra-i18n](#terra-i18n)
    + [Install and config I18nAggregatorPlugin](#install-and-config-i18naggregatorplugin)
    + [How to use i18nLoader with I18nProvider](#how-to-use-i18nloader-with-i18nprovider)
    + [Pass translated message as props](#pass-translated-message-as-props)
    + [Display transalated message without default message fallback](#display-transalated-message-without-default-message-fallback)
    + [Display transalated message with message fallback](#display-transalated-message-with-message-fallback)
- [Use terra-i18n in react_on_rails](#use-terra-i18n-in-react-on-rails)
- [FAQ](#faq)
    + [How do I](#how-do-i)

## terra-i18n

I18nProvider:
`I18nProvider` is the wrapper of `IntlProvider`. `I18nProvider` will accept an array of children instead of only one child.

i18nLoader:
`i18nLoader` is the loader to guarantee intl polyfill and locale data loaded before the component rendering.

terra-i18n relied on the [react-intl](https://github.com/yahoo/react-intl) to provide the translation functionality.

### Install and config I18nAggregatorPlugin
[I18nAggregatorPlugin](https://github.com/cerner/terra-core/tree/master/packages/terra-i18n-plugin) is the webpack plugin used to guarantee all UI translations generated from different components and saved in one place. 

`I18nAggregatorPlugin` webpack config is in [here](https://github.com/cerner/terra-core/blob/master/packages/terra-site/webpack.config.js#L70)

### How to use i18nLoader with I18nProvider
i18nLoader should be loaded only once. I18nProvider can be used multiple times.

```javascript
import { I18nProvider, i18nLoader } from 'terra-i18n';

class BaseApp extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      load: false,
      locale: props.locale,
      messages: props.messages,
    };
    this.handleLocaleChange = this.handleLocaleChange.bind(this);
  }

  componentDidMount() {
    // make sure the asynchronous setState rerun after initial rendering
    i18nLoader(this.props.locale, this.setState, this);
  }

  render() {
    // returns nothing if locale data is not ready
    if (!this.state.load) return null;
    return (
      <I18nProvider locale={this.state.locale} messages={this.state.messages} >
        ...
      </I18nProvider>
    );
  }
}

export default BaseApp;
```

### Pass translated message as props

Assumption, the `Component` has an ancestor of I18nProvider. Like:

```javascript
<I18nProvider>
  ...
  <Component/>
  ...
</I18nProvider>
```

```javascript
import React, { PropTypes } from 'react';
import { injectIntl, intlShape } from 'react-intl';

// Assume we have following translation
// {
//   'Terra.hello': 'Welcome',
//   'Terra.name': 'Welcome, {name}',
// }
const Component = ({ intl }) => (
  <span title={ intl.formatMessage({ id: 'Terra.hello' }) }>
    { intl.formatMessage({ id: 'Terra.hello' }, { name: 'Terra' }) }  
  </span>
);

Component.propTypes = {
    intl: intlShape.isRequired,
};

export default injectIntl(Component);
```

### Display transalated message without default message fallback

If you just want to display translated message, you can try to use [FormattedMessage](https://github.com/yahoo/react-intl/wiki/Components#formattedmessage).

```javascript
import React from 'react';
import { FormattedMessage } from 'react-intl';

const Component = () => (
  <FormattedMessage id='Terra.hello' values={{ name: 'Terra' }} />
)

export default Component;
```

### Display transalated message with message fallback

Provide the default message for the translation by using `defaultMessages`.

```javascript
import React from 'react';
import { FormattedMessage } from 'react-intl';

const message = defineMessages({
  greeting: {
    id: 'Terra.hello',
    description: 'Message to greet the user.',
    defaultMessage: 'Wecome Terra',
  },
});

const Component = () => (
  <FormattedMessage {...message.greeting} />
)

export default Component;
```

# Use terra-i18n in react_on_rails

React_on_rails provide the [doc on i18n](https://github.com/shakacode/react_on_rails/blob/8cb06ed35cb5c2c453bcc193282b4c091574c1b7/docs/basics/i18n.md#how-to-add-i18n).

# FAQ
## How do I:
1. Add I18n functionality to my application?
- Please follow the [internationalization section](https://github.com/cerner/terra-core#internationalizationi18n) to add it.
2. Consume translations in CDN?
- Follow the [webpack wiki doc](https://github.com/webpack/docs/wiki/configuration#outputpublicpath) to config CDN public path.
