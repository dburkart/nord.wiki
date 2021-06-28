In lieu of proper documentation, enjoy this sample nord script:

```
fn fib(n) {
    if n < 2 {
        return n
    }

    fib(n - 1) + fib(n - 2)
}

var fibonacci = fib(10)
print(fibonacci)
```

