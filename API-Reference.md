# API Reference

## Table of Contents

- [API Reference](#api-reference)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [API](#api)
    - [$validator.init](#validatorinit-inittemplate-formtemplate-void)
    - [$validator.validate](#validatorvalidate-validatefieldname-string-scope-string-boolean)
    - [$validator.validateAll](#validatorvalidateall-validateallscope-string-boolean)
    - [$validator.reset](#validatorreset-resetscope-string-void)
    - [$validator.attach](#validatorattach-attachfield--name-string-rules-string-scope-string--void)
    - [$validator.detach](#validatordetach-detachfield-string-scope-string-void)
    - [$validator.setFieldRule](#validatorsetfieldrule-setfieldrulefield--name-string-scope-string--rules-fieldvalidation-void)

## Introduction

Once you use the `FormValidator` mixin in your component, you'll gain access
to the `this.$validator` instance, which is an instance of the validator itself
in your component. Through this instance, the validator will expose it's entire
public API.

## API


### $validator.init `.init(template: FormTemplate): void`

This function provides an alternative way to initialize your form validation
rules, the other one is through declaring a `validations` option at the root
of your component.

This function is responsible for actually initializing your validation rules,
that basically means is that before you use it for the first time (assuming
you didn't declare a `validations` option in your component), the validator
won't detect any forms or fields in your component, and won't validate them.

It receives a `FormTemplate` object type that is discussed in the
[How to use](https://github.com/convenia/vue-convenia-validator/wiki/How-to-use)
section, basically it's just an object that has to follow the same structure
as the `data` in your component and it contains the validation rules for
each field in the component.

This function does not only initializes your field validations, once it receives
the validation object, it maps everything, detects all scopes you're using
in the component and exposes a `$validations` computed property in your
component, which we'll discuss later on.

This function can be used at any point in your component lifecycle, it will
simply "re-init" your form validation.

_**Example**_

```ts
export default {
  data: () => ({
    fieldOne: '',
    fieldTwo: ''
  })

  created () {
    this.$validator.init({ fieldOne: 'required', fieldTwo: 'numeric' })
  }
}
```

### $validator.validate `.validate(fieldName: string, scope?: string): boolean`

This function will trigger the validation for one specific field, it will
run through all the validation rules defined for the respective field
and check wheter any of the returns `false`.

It receives the name of field and optionally the scope of the field.
Updates the respective field flags and returns whether or not it is valid.

### $validator.validateAll `.validateAll(scope?: string): boolean`

Validates all fields registered in the validator and returns `true` if all of them
are valid, `false` otherwise. Receive an optional `scope` argument that allows
the caller to only validate the fields of a specific form scope.

### $validator.reset `.reset(scope?: string): void`

Resets the state and the validation flags of every registered field, (doesn't
affect the value of the fields) receives an optional `scope` argument that allows
the caller to only reset the fields of a specif form scope.

### $validator.attach `.attach(field: { name: string, rules: string, scope: string }): void`

Registers a new field to the validator, the field argument must have the following
shape:

```ts
{
  name: 'The name of the field, must match its HTML element and the var name in the data',
  rules: 'The validation rules of the field, same as when you define it using .init()',
  scope: 'The scope of the field, optional'
}
```

### $validator.detach `.detach(field: string, scope?: string): void`

Receives the name and optionally scope of the field and removes it from the
validator, the field will continue to exist in the component, it just won't
be tracked/validated by the validator anymore.

### $validator.setFieldRule `.setFieldRule(field: { name: string, scope: string }, rules: FieldValidation): void`

Receives an object containing name of a registered field and optionally it's
scope, and the new validation rules to be applied to it, the rules follow
the same standard as when you defined then using `.init()` or the `validations`
object, and can either be a `String`, `Array<string>` or `Object`