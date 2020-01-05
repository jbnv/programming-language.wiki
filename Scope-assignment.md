```
@var = {
// Expensive operation.
return @result;
};
```

Evaluates the scope immediately.

```
@var = lazy {
// Expensive operation.
return @result;
};
```

Evaluates the scope only when the variable is used.

```
@var = function {
// ...
return @result;
};
```

Evaluated only when the variable is invoked with `@var(...)`.

```
@var = class {
// ...
};
```

Evaluated with `new @var`.