# Rules Reference

## Table of Contents

- [Rules Reference](#rules-reference)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Rules](#rules)
    - [alphanumeric](#alphanumeric)
    - [cpf](#cpf)
    - [custom](#custom)
    - [dateFormat](#dateformat)
    - [email](#email)
    - [maxLength](#maxlength)
    - [minLength](#minlength)
    - [numeric](#numeric)
    - [pis](#pis)
    - [regex](#regex)
    - [required](#required)

## Introduction

In this section we describe each of the existing rules of the validator and
various ways you can use them. Some of these functions accept extra arguments
so you can change their behaviour, just be aware to ignore the first argument
`value`, which is present in all of then and it's simply the value of the
input that the rule will receive.

All of these functions return a boolean, if the given input value passes
the function test, it will return `true`, and the `valid` flag of the respective
field will also become `true`, otherwise it will return `false`, and its `valid`
flag also becomes `false`. Each of these rules are declared as objects with
two properties:

```ts
{ validate: 'The actual function that will test the input and validate it.'
, message: 'The default error message that will be added to the field flags if the `validate` function returns `false`.'
}
```

There are two ways to pass arguments to a rule, you can either pass them
using the string notation `'<ruleName>:<arguments>'`, which would translate to:
`'randomRule:112,"potato"'`, or `'dateFormat:MM/DD/YYYY'`. Or you can use the
object notation, where you simply pass the argument as the value of the
rule: `{ <ruleName>: <argument> }` or `{ <ruleName>: [<arguments>...] }`.

Also, when you use an object to describe the validations rules of a field, keep
in mind that these object must contain the name of the rule, and the arguments
it accepts, for rules that do not accept any extra arguments (except for the
`value`), you must always pass `true` as it's value, or `false`, if you
want to disable it for whatever reason. Example:

```ts
validations: {
  fieldOne: { required: true }
}
```


## Rules

### alphanumeric
---

```ts
/**
 *
 * Checks if all characters in a given value are alphanumeric (letters
 * and numbers), ignores whitespace.
 *
 * @param {String} value - the input value to be tested.
 * @returns {boolean} - True if the value is alphanumeric, false otherwise
 *
 * @author Viniazvd, Erik Isidore
 * @version 0.1
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: 'alphanumeric',
  fieldTwo: ['alphanumeric'],
  fieldThree: { alphanumeric: true }
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: string): boolean => {
    if (!value) return true

    return !!value.trim() && /^([0-9a-zA-Z\s]*)?$/.test(value.trim())
  },
  message: 'Deve conter apenas letras e números'
}
```

### cpf
---

```ts
/**
 * Checks if given value is a valid CPF number.
 *
 * @param {String} value - The CPF number to be validated, with or without mask.
 * @returns {Boolean} - True if it is a valid CPF, false otherwise

 * @author Vitor Luiz Cavalcanti (https://github.com/VitorLuizC)
 */
```

_**Example**_

```ts
validations: {
  fieldOne: 'cpf',
  fieldTwo: ['cpf'],
  fieldThree: { cpf: true }
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value): boolean => {
    if (!value) return true

    const isInvalid = (cpf: string, rest: number, pos: number): boolean =>
      rest !== parseInt(cpf.substring(pos, pos + 1))

    const getRest = (sum: number) => sum > 9 ? 0 : sum

    const sumDigit = (cpf: string, digit: number) =>
      11 - (cpf.substring(0, digit).split('')
        .reduce((acc, curr, index) => acc += parseInt(curr) * ((digit + 1) - index)
        , 0) % 11)

    if (!is(value, 'String')) return false

    value = value.replace(/[\D]/gi, '')

    if (!value.match(/^\d+$/)) return false

    if (value === '00000000000' || value.length !== 11) return false

    if (isInvalid(value, getRest(sumDigit(value, 9)), 9)) return false

    if (isInvalid(value, getRest(sumDigit(value, 10)), 10)) return false

    return true
  },
  message: 'CPF inválido.'
}
```


### custom
---

```ts
/**
 * Executes a callback or an array of callbacks with `value` as an argument
 * and returns true if every callback passes. This rule basically can only
 * be used with the object notation, since you have to pass a function to it.
 *
 * @param {Any} value - the input value to be validated.
 * @param {Function | Array<Function>} - The callback or array of callbacks
 * to be called on the value.
 * @returns {boolean} - Returns true if every callback passes, false otherwise.
 *
 * @author Viniazvd, Erik Isidore
 * @version 0.1
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: { custom: value => fieldOne.length === 5 },
  fieldThree: (formData) => ({ custom: value => value === formData.passwordOne }),
  fieldTwo: { custom: [
    (value) => { return value.length === 5 },
    (value) => { return Array.isArray(value) }
  ]},
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: any, ...callbacks: Function[]): boolean => {
    return callbacks.every(f => f(value))
  },
  message: 'Campo inválido'
}
```

### dateFormat
---

```ts
/**
 * Validate if the input value produces a valid date and optionally if
 * it follows a given date format.
 *
 * @param {String | Number} value - The value of the input to be validated,
 * if `value` is a String, the validator may also receive a format param to
 * check if the string has the correct format.
 * @param {String} format? - Optional parameter to validate whether the the
 * given input value has the correct format. If given, the value must be a
 * string, otherwise this parameter is completely ignored.
 * @returns {boolean} True if the given value is valid or empty, false otherwise.
 * If you want to check for empty value, use the 'required' rule.
 *
 * @author Erik Isidore
 * @version 0.1
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: 'dateFormat',
  fieldTwo: 'dateFormat:YYYY-MM-DD',
  fieldThree: ['dateFormat:MM-DD-YYYY'],
  fieldFive: { dateFormat: 'MM/DD/YYYY' },
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: string | number, format: string = 'DD/MM/YYYY'): boolean => {
    if (!value) return true

    const options = is(value, 'String') ? { format } : { }
    const date = dayjs(value, <any>options)

    return date.isValid()
  },
  message: 'Data inválida.'
}
```


### email
---

```ts
/**
 * Uses a regex defined by the RFC to validate email (http://emailregex.com/)
 *
 * @param {String} value - The input to be validated
 * @return {Boolean}
 *
 * @author Erik Isidore
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: 'email',
  fieldTwo: ['email'],
  fieldThree: { email: true }
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: string): boolean => {
    if (!value) return true

    const regex = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/

    return regex.test((value || '').trim())
  },
  message: 'E-mail inválido.'
}
```

### maxLength
---

```ts
/**
 * Checks to see if a given value is bigger than max length, if value
 * is string/array, checks the string length, if it is a number,
 * checks the value itself.
 *
 * @param {Array<any> | String | Number} value - Then given value
 * @param {Number | String} maxLength - the max length.
 * @returns {Boolean} - False if value exceeds max length.
 *
 * @author Erik Isidore
 * @version 0.1
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: 'maxLength:5',
  fieldTwo: ['maxLength:10'],
  fieldThree: { maxLength: 20 }
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: ValueType, maxLength: number | string): boolean => {
    if (typeof value !== 'number' && !value) return true

    if (Array.isArray(value) || typeof value === 'string')
      return (value || []).length <= maxLength

    return maxLength >= value
  },
  message: 'Valor acima do limite.'
}
```

### minLength
---

```ts
/**
 * Checks to see if a given value is bigger than min length, if value
 * is string/array, checks the string length, if it is a number,
 * checks the value itself.
 *
 * @param {Array<any> | String | Number} value - Then given value
 * @param {Number | String} minLength - the min length.
 * @returns {Boolean} - False if value is smaller than min length.
 *
 * @author Erik Isidore
 * @version 0.1
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: 'minLength:5',
  fieldTwo: ['minLength:10'],
  fieldThree: { minLength: 20 }
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: ValueType, minLength: number | string): boolean => {
    if (typeof value !== 'number' && !value) return true

    if (Array.isArray(value) || typeof value === 'string')
      return (value || []).length >= minLength

    return value >= minLength
  },
  message: 'Valor abaixo do limite.'
}
```

### numeric
---

```ts
/**
 * Checks if all characters in a given value are numeric, ignores whitespace.
 *
 * @param {String} value - The input value to be validated.
 * @returns {Boolean} - True if the field is numeric, false otherwise.
 *
 * @author Viniazvd, Erik Isidore
 * @version 0.1
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: 'numeric',
  fieldTwo: ['numeric'],
  fieldThree: { numeric: true }
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: string): boolean => {
    if (!value) return true

    return !!value.trim() && /^(\d+(\.\d+)?$)/.test(value.trim())
  },
  message: 'Deve conter apenas números.'
}
```


### pis
---

```ts
/**
 * Checks if a given value is a valid PIS number.
 *
 * @param {value} value - the input value to be validated.
 * @returns {boolean} - Returns true if the value is a valid PIS, false otherwise.
 *
 * @author Viniazvd, Erik Isidore
 * @version 0.1
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: 'pis',
  fieldTwo: ['pis'],
  fieldThree: { pis: true }
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: string): boolean => {
    if (!value) return true

    const FTAP = '3298765432'
    const numPis = (value + '').replace(/[^\d]+/g, '')

    const total = FTAP
      .split('')
      .reduce((total, digit, index) => total + (+numPis[index] * +digit), 0)

    let rest: number | string = (total % 11)

    if (rest !== 0) rest = 11 - rest

    if (rest === 10 || rest === 11) rest = (rest + '').slice(1, 2)

    if (+rest !== +(numPis.slice(10,11))) return false

    return true
  },
  message: 'Número de PIS inválido'
}
```


### regex
---

```ts
/**
 * Receives a value and a regular expression and returns the result of
 * executing the regex on the value. (This function currently has a bug,
 * if you try to pass its arguments using the string notation `regex:/\D/`,
 * it does not parse the string and transforms it into a RegExp object)
 *
 * @param {String} value - Input value.
 * @param {Regex} regex - Regular expression object.
 * @returns {boolean}
 *
 * @author Erik Isidore
 * @version 0.1
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: 'regex:/\D/',
  fieldTwo: ['regex:/\w/'],
  filedThree: { regex: /\D/ }
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: string, regex: RegExp): boolean => {
    if (!value) return true

    if (!is(value, 'String') || !is(regex, 'RegExp')) return false

    return !!value && regex.test(value)
  },
  message: 'Formato inválido.'
}
```

### required
---

```ts
/**
 * Validate if the given value is not empty
 *
 * @param {Any} value - The value of the input to be validated.
 * @returns {boolean} - True if the given value is not empty, false otherwise.
 *
 * @author Viniazvd, Erik Isidore
 * @version 0.1
 */
```

_**Example:**_

```ts
validations: {
  fieldOne: 'required',
  fieldTwo: ['required'],
  fieldThree: { required: true }
}
```

_**Code:**_

```ts
const rule: ValidationRule = {
  validate: (value: any): boolean => {
    if (Array.isArray(value)) return !!value.length
    if (typeof value === 'object') return !!Object.keys(value).length
    if (typeof value === 'string') return !!value.trim().length
    if (typeof value === 'number') return !!value
    if (typeof value === 'boolean') return true

    return !!value
  },
  message: 'Campo obrigatório.'
}
```