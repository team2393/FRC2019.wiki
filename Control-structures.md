### Invoke Method

Invoke method in same class:

```
name_of_method();
method_that_takes_arguments(42, "Some Text");
```

Invoke method in an object:
```
some_object.name_of_method();
```

Invoke a class method (`static` on that class):
```
NameOfClass.name_of_method();
```

### 'If'

```
if (some_true_or_false_condition)
    do_one_thing();
```

```
if (some_true_or_false_condition)
    do_one_thing();
else
    do_something_else();
```

```
if (some_true_or_false_condition)
{
    do_one_thing();
    do_another_thing();
}
else
{
    do_something_else();
    and_then_yet_something_else();
}
```

Beware of
```
if (some_true_or_false_condition);
    will_always_do_this();
```
because that's really
```
if (some_true_or_false_condition)
    /* Do nothing, really */;

will_always_do_this();
```


### 'while'

```
while (some_condition)
{
    do_something();
    do_another_thing();
}
```
   
```
do
{
    do_something();
    do_another_thing();
}
while (some_condition);
```

### 'for'

The 'for' loop is syntactical sugar for an equivalent 'while' loop.

```
for (/* Initial code */ ;  /* while condition */;   /* end-of-while-loop-code */)
{
    /* while loop code */
}
```


Example:

```
// Print numbers 0 to 99
for (int i=0; i<100; ++i)
{
    System.out.println(i);
}
```
is the same as
```
int i=0;
while (i<100)
{
    System.out.println(i);
    ++i;
}
```
