Below are instruction for migrating from terra-form components to the new individually packaged terra form components.

## Field

The terra-form `<Field />` component has been replaced with a new package, [terra-form-field](https://www.npmjs.com/package/terra-form-field). Below are code samples of each. Note the difference in the imports.

```jsx
// Old Field
import Field from 'terra-form/lib/Field';

<Field
  label="Old field"
  labelAttrs={{ className: 'custom-class-name' }}
  error="This field is required"
  help="Some help text"
  required
>
  // children
</Field>
``` 

```jsx
// New Field
import Field from 'terra-form-field';

<Field
  label="New field"
  labelAttrs={{ className: 'custom-class-name' }}
  error="This field is required"
  help="Some help text"
  required
 >
  // children
</Field>
```
### Prop Changes

#### Added Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| errorIcon |	element	| optional | `<IconError />` | Error Icon to display when the input is invalid. |
| hideRequired | bool | optional | false | Whether or not to hide the required indicator on the label.
| isLabelHidden	| bool| optional| false	| Whether or not the label is visible. Use this props to hide a label while still creating it on the DOM for accessibility. |
| showOptional | bool | optional | false | Whether or not to append the 'optional' label to a non-required field label. |

----

## Fieldset

The terra-form `<Fieldset />` component has been replaced with a new package, [terra-form-fieldset](https://www.npmjs.com/package/terra-form-fieldset). Below are code samples of each. Note the difference in the imports.

```jsx
// Old Fieldset
import Fieldset from 'terra-form/lib/Fieldset';

<Fieldset
  legend="Old fieldset"
  legendAttrs={{ className: 'custom-class-name' }}
  error="This field is required"
  help="Some help text"
  required
  isInline
  >
    // children
</Fieldset>
```

```jsx
// New Fieldset
import Fieldset from 'terra-form-fieldset';

<Fieldset
  legend="Do you have any Children?"
  legendAttrs={{ className: 'custom-class-name' }}
  help="Families are eligible for family package plans"
  required
  isInline
  >
    // children
</Fieldset>
```

### Prop Changes

#### Removed Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| error | node | optional | null | Error message for when the input is invalid. |
| isInline | bool | optional | false| Determines whether the fieldset is an inline fieldset. |

----

## Input

The terra-form `<Input />` component has been replaced with a new package, [terra-form-input](https://www.npmjs.com/package/terra-form-input). Below are code samples of each. Note the difference in the imports.

```jsx
// Old Input
import Input from 'terra-form/lib/Input';

<Input
  name="foo"
  defaultValue="bar"
  required
/>
```

```jsx
// New Input
import Input from 'terra-form-input';

<Input
  name="foo"
  defaultValue="bar"
  required
/>
```
### Prop Changes

#### Added Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| disabled | bool | optional | false | Whether the input is disabled. |
| isInvalid | bool | optional | false | Whether the input is invalid. |
| onBlur | func | optional | undefined | Function to trigger when the input loses focus. |
| onFocus | func | optional | undefined | Function to trigger when the input gains focus. |

----

## TextField

The terra-form `<TextField />` component can be replaced with the `<InputField />` component from  [terra-form-input](https://www.npmjs.com/package/terra-form-field). 

Below are code samples of each. Note the difference in the imports.

```jsx
// Old TextField
import TextField from 'terra-form/lib/TextField';

<TextField
  type="email"
  label="Email Address"
  labelAttrs={{ className: 'custom-class-name' }}
  name="email"
  defaultValue=""
  error="This field is required"
  help="This will not be shared with outside sources"
  inputAttrs={{ className: 'custom-class-name' }}
  minLength={8}
  maxLength={75}
  required
/>
```

```jsx
// New InputField 'TextField' examlpe
import InputField from 'terra-form-input/lib/InputField';

<InputField
  label="Email Address"
  labelAttrs={{ className: 'custom-class-name' }}
  name="email"
  defaultValue=""
  error="This field is required"
  help="This will not be shared with outside sources"
  inputAttrs={{ className: 'custom-class-name', type: 'email', minLength: 8, maxLength: 75 }}
  required
  isInvalid
/>
```

### Prop Changes
The `inputId` prop is required on the `<InputField />`. The `label` prop is also required on the `<InputField />`. This is to help improve accessibility of the forms. If your design does not display a label, the label in the `<InputField />` can be visually hidden while remaining available to screen readers by setting the `isLabelHidden` prop on the `<InputField />`.

The `minLength`, `maxLength`, `name`, and `type` props from `<TextField />` have been replaced in `<InputField />` with the ability to set these attributes via the `inputAttrs` prop.

#### Removed Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| maxLength | number | optional | null | Maximum number of characters user can input in this field. |
| minLength	| number | optional | null | Minimum number of characters user must input in this field. |
| name | string | optional | null | Name of the input attribute. |
| type | string | optional | 'text' | The input type. |

#### Added Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| errorIcon |	element | optional |  Field.defaultProps.errorIcon | Error Icon to display when the input is invalid. |
| hideRequired | bool | optional | false | Whether or not to hide the required indicator on the label. |
| isInvalid | bool | optional | false | Whether or not the field is invalid. |
| isLabelHidden | bool | optional | false | Whether or not the label is visible. Use this props to hide a label while still creating it on the DOM for accessibility. |
| showOptional | bool | optional | false | Whether or not to append the 'optional' label to a non-required field label. |

----

## NumberField

The terra-form `<NumberField />` component can be replaced with the `<InputField />` component from  [terra-form-input](https://www.npmjs.com/package/terra-form-field). 

Below are code samples of each. Note the difference in the imports.

```jsx
// Old NumberField
import NumberField from 'terra-form/lib/NumberField';

<NumberField
  label="Sales Tax Rate"
  labelAttrs={{ className: 'custom-class-name' }}
  name="sales_tax_rate"
  value={0.075}
  error="This field is required"
  help="Your county's office may have this information"
  max={1}
  min={0}
  step={0.1}
  inputAttrs={{ className: 'custom-class-name' }}
  isInline
  required
/>
```

```jsx
// New InputField 'NumberField' examlpe
import InputField from 'terra-form-input/lib/InputField';

<InputField
  label="Sales Tax Rate"
  labelAttrs={{ className: 'custom-class-name' }}
  name="sales_tax_rate"
  value={0.075}
  error="This field is required"
  help="Your county's office may have this information"
  inputAttrs={{ className: 'custom-class-name', type: 'number', min: 0, max: 1, step: 0.1 }}
  isInline
  required
  isInvalid
  inputId="input-id"
/>
```

### Prop Changes
The `inputId` prop is required on the `<InputField />`. The `label` prop is also required on the `<InputField />`. This is to help improve accessibility of the forms. If your design does not display a label, the label in the `<InputField />` can be visually hidden while remaining available to screen readers by setting the `isLabelHidden` prop on the `<InputField />`.

The `max`, `min`, `name`, and `step` props from `<NumberField />` have been replaced in `<InputField />` with the ability to set these attributes via the `inputAttrs` prop.

#### Removed Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| max | number | optional | null | Maximum value allowed for the input. |
| min	| number | optional | null | Minimum value allowed for the input. |
| name | string | optional | null | Name of the input attribute. |
| step |	number | optional | null | Incremental steps for increasing and descreasing the value. |

#### Added Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| errorIcon |	element | optional |  Field.defaultProps.errorIcon | Error Icon to display when the input is invalid. |
| hideRequired | bool | optional | false | Whether or not to hide the required indicator on the label. |
| isInvalid | bool | optional | false | Whether or not the field is invalid. |
| isLabelHidden | bool | optional | false | Whether or not the label is visible. Use this props to hide a label while still creating it on the DOM for accessibility. |
| showOptional | bool | optional | false | Whether or not to append the 'optional' label to a non-required field label. |

----

## Textarea

The terra-form `<Textarea />` component has been replaced with a new package, [terra-form-textarea](https://www.npmjs.com/package/terra-form-area). Below are code samples of each. Note the difference in the imports.

```jsx
// Old Textarea
import Textarea from 'terra-form/lib/Textarea';

<Textarea
  name="description"
  value="Some content in a textarea"
  required
 />
```

```jsx
// New Textarea
import Textarea from 'terra-form-textarea';

<Textarea
  name="description"
  value="Some content in a textarea"
  required
 />
```

### Prop Changes

#### Added Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| disabled | bool | optional | false | Whether the textarea is disabled. |
| isAutoResizable | bool | optional | false | Whether the textarea can be auto-resized vertically. |
| isInvalid | bool | optional | false | Whether the form is invalid. |
| onFocus | func | optional | none | Function to trigger when user focuses on this textarea. |
| rows | number | optional | null | Value to set for the rows attribute of the textarea. This takes presidence over size when setting the height of the textarea.|
| size | string | optional | 'small' | The size of the textarea. Sizes the textarea by setting the rows attribute to the number corresponding to this value. |

----

## TextareaField

The terra-form `<TextareaField />` component has been replaced with a new package, [terra-form-textarea](https://www.npmjs.com/package/terra-form-area). Below are code samples of each. Note the difference in the imports.

```jsx
// Old TextareaField
import TextareaField from 'terra-form/lib/TextareaField';

<TextareaField
  name="description"
  label="Description"
  labelAttrs={{ className: 'custom-class-name' }}
  error="This field is required"
  cols={20}
  rows={10}
  value="Some content in a textarea"
  inputAttrs={{ className: 'custom-class-name' }}
  required
/>
```

```jsx
// New TextareaField
import TextareaField from 'terra-form-textarea/lib/TextareaField';

<TextareaField
  name="description"
  label="Description"
  labelAttrs={{ className: 'custom-class-name' }}
  error="This field is required"
  value="Some content in a textarea"
  inputAttrs={{ className: 'custom-class-name', cols: '20', rows: '10' }}
  required
  isInline
  inputId="textarea-id"
/>
```

### Prop Changes
The `inputId` prop is required on the `<TextareaField />`. The `label` prop is also required on the `<TextareaField />`. This is to help improve accessibility of the forms. If your design does not display a label, the label in the `<TextareaField />` can be visually hidden while remaining available to screen readers by setting the `isLabelHidden` prop on the `<TextareaField />`.

The `minLength`, `maxLength`, `name`, and `cols`, `rows` props from `<TextareaField />` have been replaced in `<InputField />` with the ability to set these attributes via the `inputAttrs` prop.

#### Removed Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| cols |	number | optional | null | How many columns the textarea should have. |
| maxLength | number | optional | null | Maximum number of characters user can input in this field. |
| minLength	| number | optional | null | Minimum number of characters user must input in this field. |
| name | string | optional | null | Name of the input attribute. |
| rows | number | optional | null | How many rows the textarea should have. |



#### Added Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| errorIcon |	element | optional |  Field.defaultProps.errorIcon | Error Icon to display when the input is invalid. |
| hideRequired | bool | optional | false | Whether or not to hide the required indicator on the label. |
| isInvalid | bool | optional | false | Whether or not the field is invalid. |
| isLabelHidden | bool | optional | false | Whether or not the label is visible. Use this props to hide a label while still creating it on the DOM for accessibility. |
| showOptional | bool | optional | false | Whether or not to append the 'optional' label to a non-required field label. |

----

## Control (Checkbox)

The terra-form `<Control />` component can be replaced with the `<Checkbox />` component from  [terra-form-checkbox](https://www.npmjs.com/package/terra-form-checkbox). 

Below are code samples of each. Note the difference in the imports.

```jsx
// Old Control
import Control from 'terra-form/lib/Control';

<Control
  type="checkbox"
  defaultChecked={true}
  id="form-checkbox1" 
  inputAttrs={{ className: 'custom-class-name' }}
  labelText="Do you want to improve health care?"
  labelTextAttrs={{ className: 'custom-class-name' }}
  name="improve-health-care"
  onChange={() => { }}
  value="hc"
  isInline 
/>
```

```jsx
// New Checkbox 'Control' examlpe
import Checkbox from 'terra-form-checkbox';

<Checkbox
  defaultChecked={true}
  id="form-checkbox2" 
  inputAttrs={{ className: 'custom-class-name' }}
  labelText="Do you want to improve health care?"
  labelTextAttrs={{ className: 'custom-class-name' }}
  name="improve-health-care"
  onChange={() => { }}
  value="hc"
  isInline 
/>
```

### Prop Changes

The `type` prop from the `Control` component is no longer needed on the `Checkbox` component as the type is defaulted to `checkbox` in the `Checkbox` component.

#### Removed Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| type | string | optional | null | The input type. |

#### Added Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| disabled | bool | optional | false | Whether the checkbox element is disabled. |
| isLabelHidden | bool | optional | false | Whether the label is hidden. |
| onBlur | func | optional | undefined | Function to trigger when focus is lost from the checkbox. |
| onFocus | func | optional | undefined | Function to trigger when user focuses on the checkbox. |

----

## Control (Radio)

The terra-form `<Control />` component can be replaced with the `<Radio />` component from  [terra-form-radio](https://www.npmjs.com/package/terra-form-radio). 

Below are code samples of each. Note the difference in the imports.

```jsx
// Old Control
import Control from 'terra-form/lib/Control';

<Control
  type="radio"
  defaultChecked={true}
  id="form-radio1" 
  inputAttrs={{ className: 'custom-class-name' }}
  labelText="Do you want to improve health care?"
  labelTextAttrs={{ className: 'custom-class-name' }}
  name="improve-health-care"
  onChange={() => { }}
  value="hc"
  isInline 
/>
```

```jsx
// New Radio 'Control' examlpe
import Radio from 'terra-form-radio';

<Radio
  defaultChecked={true}
  id="form-radio2" 
  inputAttrs={{ className: 'custom-class-name' }}
  labelText="Do you want to improve health care?"
  labelTextAttrs={{ className: 'custom-class-name' }}
  name="improve-health-care"
  onChange={() => { }}
  value="hc"
  isInline 
/>
```

### Prop Changes

The `type` prop from the `Control` component is no longer needed on the `Radio` component as the type is defaulted to `radio` in the `Radio` component.

#### Removed Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| type | string | optional | null | The input type. |

#### Added Props
| Prop Name	| Type | Is Required | Default Value | Description |
|-----------|------|-------------|---------------|-------------|
| disabled | bool | optional | false | Whether the checkbox element is disabled. |
| isLabelHidden | bool | optional | false | Whether the label is hidden. |
| onBlur | func | optional | undefined | Function to trigger when focus is lost from the checkbox. |
| onFocus | func | optional | undefined | Function to trigger when user focuses on the checkbox. |