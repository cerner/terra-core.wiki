## CSS
 * Follow [Sass guidelines](https://sass-guidelin.es/)
 * Conform with [stylelint](https://github.com/stylelint/stylelint) conventions. Use [stylelint-config-terra](https://github.com/cerner/stylelint-config-terra) to keep in sync
## JavaScript
* Follow [Airbnb javascript guidelines](https://github.com/airbnb/javascript)
* Conform with [ESlint](http://eslint.org/) conventions
* Use [browserslist-config-terra](https://github.com/cerner/browserslist-config-terra) for shared list of supported browsers
## React
More information on [React](https://reactjs.org/).

### Bind function to a component in constructor

```jsx
// Good
constructor(props) {
  super(props);
  this.handleChange = this.handleChange.bind(this);
}

// Bad
onChange={e => this.handleChange(e)}

// Bad
onChange={this.handleChange.bind(this)}
```

### Prefix event handler with `handle`

```jsx
// Good
handleOnClick(e) {
  const { onClick } = this.prop
  onClick && onClick(e)
}
onClick={this.handleOnClick}

// Bad
onClick={onClick}
```

### Functional components vs Class components
* Define a functional component if component **does not** require state and/or lifecycle hooks
* Define a class component if component **requires** state and/or lifecycle hooks
```jsx
// Good
const Component = (props) => {
  ...
  return <FinalReactComponent />;
};

// Bad
class Component extends React.Component {
  render() {
    return <FinalReactComponent />;
  }
}
```

## React PropType Conventions
More information on React [PropTypes](https://github.com/facebook/prop-types#prop-types).

### Define propTypes and defaultProps before component implementation

```jsx
const propTypes = {
 isDisabled: PropTypes.bool,
 onClick: PropTypes.func,
 text: PropTypes.string,
 variant: PropTypes.oneOf(['link', 'outline']),
};

const defaultProps = {
 isDisabled: false,
};

// Component definition
const Button = (props) => {
  ...
}

Button.propTypes = propTypes;
Button.defaultProps = defaultProps;
```

### Minimal prop names

```jsx
// good
propName

// Bad
longPropNameThatEveryoneMustTypeForever

// Bad
p
```

### Mirror DOM

```jsx
// Good
className

// Bad
themeType
```

```jsx
// Good
onClick

// Bad
whenClicked
```
### Use is/has prefix for boolean prop. If boolean prop represents an html boolean attribute, use the html attribute.
```jsx
// Good
isLoading

// Bad
loading
```
#### Exceptions
* If a boolean prop is used to represent an html boolean attribute, use the html attribute name 
```jsx
// Good
<input required />

// Bad
<input required={isRequired} />
```
### Use plurals for array props

```jsx
// Good
items

// Bad
list
```

### Denote required props

```jsx
// Good
MyComponent.propTypes = {
  requiredString: React.PropTypes.string.isRequired
}

// Bad
MyComponent.propTypes = {
  requiredString: React.PropTypes.string
}
```