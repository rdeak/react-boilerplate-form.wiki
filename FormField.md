# Purpose

FormField provides rules for a single form field. Every field on a form must have unique name. Name should be defined by HTML 5 name attribute convention.
Also it can hold metadata needed for 3rd party library integration.

Rules is defined by two categories:
* validators
* decorators

Field can be ingnored onSubmitCallback (e.g. for confirm password field)

# API

```javascript
import {FormField} from 'react-boilerplate-form';
const field = new FormField('A');
```

## getName()

## addValidator(validationCallback, errorMessage)

## addValidators(listOfFieldValidators)

## getValidators()

## required()

## isRequired()

## addDecorator(valueDecorationCallback)

## addDecorators(listOfValueDecorators)

## getDecorators()

## decorateValue(fieldValue)

## hasEqualValueAs(anotherFieldName, errorMessage)

## stopValidationOnFirstFail(flag)

## addOption(optionLabel, optionValue)

## addOptions(listOfOptions)

## getOptions()

## setPlaceholder(placeholder)

## getPlaceholder()

## setMetadata(metadata)

## getMetadata()

## validate(formValues)

## ignoreValue(flag)

## isValueIgnored()

