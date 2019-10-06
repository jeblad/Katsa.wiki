# Examples

A core example of a module can be found at [Module:Test](../examples/module-test.lua.html). This example registers four spies, one for each of `carp()`, `cluck()`, `croak()`, and `confess()`.

When called they give a resulting output as described by the following. The previous example module and the following wikipages can be loaded by calling `composer import` in the Katsa extension directory.

## Examples

### Carp

The following line should not give a visible output, it should only give output in the console.

    {{#invoke:Test|carp}}

This is 

### Cluck

The following line should not give a visible output, it should only give output in the console.

    {{#invoke:Test|cluck}}

### Croak

The following line should give an error message reading “Lua error: Croak called: croak croak croak.”

    {{#invoke:Test|croak}}

### Confess

The following line should give an error message reading “Lua error in Module:Test at line 22: Confess called: confess confess confess.” The line number can change somewhat.

    {{#invoke:Test|confess}}
