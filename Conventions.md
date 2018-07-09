## CSS
 * Follow [Sass guidelines](https://sass-guidelin.es/)
 * Conform with [stylelint](https://github.com/stylelint/stylelint) conventions
## JavaScript
* Follow [Airbnb javascript guidelines](https://github.com/airbnb/javascript)
* Conform with [ESlint](http://eslint.org/) conventions
## [React](https://reactjs.org/)
  * [Bind function to a component in constructor](#bind-function-to-a-component-in-constructor)
  * [Prefix event handler with `handle`](#prefix-event-handler-with-handle)
  * [Functional components vs class components](#functional-components-vs-class-components)
### [PropTypes](https://github.com/facebook/prop-types#prop-types)
  * [Minimal Prop Names](#minimal-prop-names)
  * [Mirror DOM](#mirror-dom)
  * [Use plurals for array props](#use-plurals-for-array-props)
  * [Denote required props](#denote-required-props)

## Bind function to a component in constructor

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

## Prefix event handler with `handle`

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

## Functional components vs Class components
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