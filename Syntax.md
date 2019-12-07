Quack syntax consists of commands, values, and blocks.

# Commands
Commands tell Quack what the user wants to do. Commands include `say`, `call`, `set`, `option` and others. See individual command pages for more details.

Commands can have zero, one, or more values attached to them. In the case of `if` commands, a block follows the conditional instead.

An example of commands with no values:
```
newline
```

An example of commands that takes one value:
```
say "hello world!"
```

An example of commands that takes two values:
```
option "Continue" "some_passage"
```

An example of an if command with a block.
```
if hp < 0 {

}
```

# Values
There are multiple types of values. Most commands that take values can take any kind of value, though there are exceptions. For example, a `call` command can only take a `function_call` value, while a `set` command's first value must be a `variable` type.

The different types of value are listed below:

## Array Literal
An `array_literal` is an array of values. Each element of the array can in turn be of other types of value. E.g.

```
set some_array = [1, 2, "three", four()]
```

It is possible to nest arrays.

## Function Call
A `function_call` is used to call a GML script. The name of the function call must match the name of the script in the GML game. The function_call can accept multiple arguments, each argument is a value, and can in turn be other function_calls. E.g

```
call func(1, two, three(), [4, 5], "sx")
```
In the above example, `two` is a variable, `three()` is another GML script named `three`, `[4, 5]` is an array literal

## Number Literal
A `number_literal` is any number. E.g.
```
set num = 0.12345
```
```
set num = .1
```
```
set num = 4
```

GML keywords such as `self`, `other`, `all`, and `noone` also produce number literals. E.g
```
set target = noone
```
The result of the above example is that the instance variable `target` is set to the value of `noone` which is the same as `-4`

GML keywords `true` and `false` also produce number literals 1 and 0 respectively.

## String Literal
A `string_literal` value is any plain string. E.g.
```
say "hello world!"
```

String literals can use either single or double quotes. To use quote characters inside the string, escape with a backslash.

String literals can span multiple lines in order to include newline characters. Explicit newlines can be added using the `newline` command.

## Undefined
An `undefined` value produces the GML value `undefined`

## Variable
A `variable` value accesses GML variables. The scope is the instance calling the dialogue.
```
say greeting_var
```
In the above example, the instance variable `greeting_var` is used

Global variables are possible using the `global.` prefix
```
say global.sample_text
```

Map, lists, grids, and arrays are also accessible
```
say global.translation[? "greeting"]
```

Subscritable values like maps and lists can additionally take another value as its subscript
```
say instances[| get_index(id)]
```

Object scope variables are not supported, use a script to access variables in other instances.