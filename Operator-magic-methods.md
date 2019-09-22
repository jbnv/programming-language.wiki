**__operator(string $name, mixed $operand)** Value returned by `$object <name> $operand`.

**__plus(mixed $operand)** Value returned by `$object + $operand`.

**__minus(mixed $operand)** Value returned by `$object - $operand`.

**__and(mixed $operand)** Value returned by `$object & $operand`.

**__or(mixed $operand)** Value returned by `$object | $operand`.

**__not()** Value returned by `!$object`.

**__offsetGet(mixed $offset)** Value returned by `$object[$offset]`.

**__invoke(...)** Value returned by `$object(...)`.

**__equals(mixed $standard)** Value returned by `$object == $standard`.

**__matches(mixed $standard)** Value returned by `$object === $standard`.

**__lessThan(mixed $standard)** Value returned by `$object < $standard`.

**__greaterThan(mixed $standard)** Value returned by `$object > $standard`.

## Evaluations

* `$candidate != $standard` is evaluated as `!($candidate == $standard)`. 
* `$candidate !== $standard` is evaluated as `!($candidate === $standard)`.
* `$candidate >= $standard` is evaluated as `($candidate == $standard) || ($candidate > $standard)`. 
* `$candidate <= $standard` is evaluated as `($candidate == $standard) || ($candidate < $standard)`.

