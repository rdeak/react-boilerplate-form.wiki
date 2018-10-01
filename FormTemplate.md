# Purpose

FormTemplate provides form interface for all fields. Every field component has instance of FormTemplate as prop.

# API

## getValues()

returns object with copy of all form filed values. Key is field name.

## getActiveProfiles()

returns copy of all current active profiles

## getFormErrors()

returns copy of all current form errors

## getFieldErrors()

returns copy of all field errors

## getField(name)

returns field rules with a given name, if field doesn't exist error will be thrown.

## hasField(name)

check if field with given name exists

## onFieldChange(event)

logic for handling change event on field

## onFieldBlur(event)

logic for handling blur event on field

## getInputHandlers(fieldName)

generates props needed for integration with form for a given field name

## getRadioHandlers(fieldName)

generates props needed specific for radio and checkobx for integration with form for a given field name

## validateField(fieldName)

execute a given field validators and set errors on template

## validateFields()

execute all fields validators and set errors on template

## validateForm()

execute all form validators and set errors on template

## validate()

execute all form and field validators and set errors on template

## submit(onSubmitCallback)

validate form and all fields and if there are no errors executes onSubmitCallback

## reset()

reset form to default (initial values)

## isDirty(fieldName)

returns true when field with given name has been changed

## isDirty()

returns true when any field has been changed

## isPristine(fieldName)

returns false when field with given name has been changed

## isPristine()

returns false when any field has been changed

## isValid()

## isValid(fieldName)

## isInvalid()

## isInvalid(fieldName)