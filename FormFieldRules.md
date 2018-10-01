# Purpose

FormFieldRules contains all form fields validation and decoration rules and provides logic for working with them.
List of fields with unique name should be passed on instantiation. All field rules are immutables.
Rules for single field can be defined as [FormField](FormField), [TextFormField](TextFormField), [NumberFormField](NumberFormField) or [DateFormField](DateFormField) class.

# API

```javascript
import {FormFieldRules, FormField} from 'react-boilerplate-form';
const fieldRules = new FormFieldRules(new FormField('A'), new FormField('B'), new FormField('C'), ...);
```

## addField

adds a new field rules (with unique name) to list of rules.

```javascript
import {FormFieldRules, FormField} from 'react-boilerplate-form';
const fieldRules = new FormFieldRules();
fieldRules.addField(new FormField('A'));
```

## getField

retravies copy of field rules

```javascript
import {FormFieldRules, FormField} from 'react-boilerplate-form';
const fieldRules = new FormFieldRules(new FormField('A'));
const fieldRule = fieldRules.getField('A');
```


## getFieldNames

retrives list of all field names

```javascript
import {FormFieldRules, FormField} from 'react-boilerplate-form';
const fieldRules = new FormFieldRules(new FormField('A'), new FormField('B'));
const fieldNames = fieldRules.getFieldNames();
```

## getFields

retrives copy of all field rules

```javascript
import {FormFieldRules, FormField} from 'react-boilerplate-form';
const fieldRules = new FormFieldRules(new FormField('A'), new FormField('B'));
const fields = fieldRules.getFields();
```

## hasField

check if rules contain field with a given name

```javascript
import {FormFieldRules, FormField} from 'react-boilerplate-form';
const fieldRules = new FormFieldRules(new FormField('A'));
const fieldAExists = fieldRules.hasField();
const fieldCExists = fieldRules.hasField();
```

## getFieldOptions

fetch field options, convininent way for list of values in select or grouping radio buttons and checkbox

```javascript
import {FormFieldRules, FormField} from 'react-boilerplate-form';
const field = new FormField('A').addOption('Label 1', '1'). addOption('Label 2', 2);
const fieldRules = new FormFieldRules(new FormField('A'));
const options = fieldRules.getFieldOptions();
```

## validateField

executes all validators for a given field, field name is mandatory, returns promise

```javascript
import {FormFieldRules, FormField} from 'react-boilerplate-form';
const field = new FormField('A').addValidator(()=>false, 'some error message');
const fieldRules = new FormFieldRules(new FormField('A'));
fieldRules.validateField('A').then(
   isValid => console.log('validation status: ' + isValid);
);
```

## validateFields

executes all validators for all fields, returns promise

```javascript
import {FormFieldRules, FormField} from 'react-boilerplate-form';
const fieldA = new FormField('A').addValidator(()=>false, 'some error message');
const fieldA = new FormField('B').addValidator(()=>false, 'some other error message');
const fieldRules = new FormFieldRules(new FormField('A'), new FormField('B'));
fieldRules.validateFields('A').then(
   isValid => console.log('validation status: ' + isValid);
);
```
