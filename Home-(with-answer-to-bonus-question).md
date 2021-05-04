## Welcome to the frontend-assessment wiki!

For the explanation of why `('b' + 'a' + + 'a' + 'a').toLowerCase()` is `'banana'`.

In this part `'a' + + 'a'`, we're telling JavaScript to add the `'a'` in the right side to the `'a'` to the left. But because of the extra `+` JavaScript will try to coerce the 'a' on the right side first into a number because JavaScript thinks that we're adding a positive number like this `2 + (+3)`. But coercing a string that contains letters will result to `NaN`. So this `'a' + + 'a'` will turn into `'aNaN'`. And the whole thing will result to `'banana'` because of `toLowerCase`.