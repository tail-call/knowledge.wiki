# Javascript

## Scientific string coercion performance comparison
I _(very carefully)_ measured that `'' + something` is 5% faster than `String(something)`. I still prefer latter for string coercion.