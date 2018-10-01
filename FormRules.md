# Purpose

FormRules contains specific form validation and decoration rules and provides logic for working with them.
List of global form validators should be passed on instantiation.
See [FormValidator](FormValidator) for details.

# API

```javascript
import {FormRules, FormValidator} from 'react-boilerplate-form';
const formRules = new FormRules(
   new FormValidator(()=>true, 'some error message'),   
   new FormValidator(()=>true, 'some another error message'),
   ...
);
```

## addValidator

adds new [validator](FormValidator), convinent for dynamic rule definition

```javascript
import {FormRules, FormValidator} from 'react-boilerplate-form';
const formRules = new FormRules();
formRules.addValidator(()=>true, 'some error message');
```

## getValidators

retrives copy of all validators

```javascript
import {FormRules, FormValidator} from 'react-boilerplate-form';
const formRules = new FormRules(
   new FormValidator(()=>true, 'some error message'),   
   new FormValidator(()=>true, 'some another error message'),
   ...
);
const validators = formRules.getValidators();
```

## validate

executes all validators on form, returns promise

```javascript
import {FormRules, FormValidator} from 'react-boilerplate-form';
const formRules = new FormRules(
   new FormValidator(()=>true, 'some error message'),   
   new FormValidator(()=>true, 'some another error message'),
   ...
);
formRules.validate()
.then(
   isValid => console.log('validation result: '+isValid)
);
```