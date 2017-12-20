# FAQ

## I upgraded to buttercup 1.9 and my self-written matchers break, why?

Buttercup 1.9 changed the way matchers work by turning arguments into closures. This allows the new syntax for `:to-raise` to simply accept an expression instead of requiring a lambda form. Sadly, this requires you to change the way you write matchers.

To get the real value of arguments passed to your matcher, you have to call `funcall` on them.