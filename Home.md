# FAQ

## I upgraded to buttercup 1.9 and my self-written matchers break, why?

Buttercup 1.9 changed the way matchers work by turning arguments into closures. This allows the new syntax for `:to-raise` to simply accept an expression instead of requiring a lambda form. Sadly, this requires you to change the way you write matchers.

To get the real value of arguments passed to your matcher, you have to call `funcall` on them.

Example from [lua-mode](https://github.com/immerrr/lua-mode), see [Debian bug #877398](https://bugs.debian.org/877398):
Before:
``` lisp
(defun to-be-fontified-as (text faces)
  (let ((expected-faces (lua-mk-font-lock-faces faces))
        (result-faces (lua-get-line-faces text))
        (lineno 1))
    (when (/= (length expected-faces) (length result-faces))
        (buttercup-fail "\
Fontification check failed for:
%S
  Text contains %d lines, face list contains %d lines"
                        text (length result-faces) (length expected-faces)))
    (while expected-faces
      (unless (equal (car expected-faces) (car result-faces))
        (buttercup-fail "\
Fontification check failed on line %d for:
%S
  Result faces:   %S
  Expected faces: %S"
                        lineno text (car expected-faces) (car result-faces)))
      (setq expected-faces (cdr expected-faces)
            result-faces (cdr result-faces)
            lineno (1+ lineno)))
    (cons t "Fontification check passed")))
```
has been replaced with
``` lisp
(defun to-be-fontified-as (text faces)
  (let ((expected-faces (lua-mk-font-lock-faces (funcall faces)))
        (result-faces (lua-get-line-faces (funcall text)))
        (lineno 1))
    (when (/= (length expected-faces) (length result-faces))
        (buttercup-fail "\
Fontification check failed for:
%S
  Text contains %d lines, face list contains %d lines"
                        (funcall text) (length result-faces) (length expected-faces)))
    (while expected-faces
      (unless (equal (car expected-faces) (car result-faces))
        (buttercup-fail "\
Fontification check failed on line %d for:
%S
  Result faces:   %S
  Expected faces: %S"
                        lineno (funcall text) (car expected-faces) (car result-faces)))
      (setq expected-faces (cdr expected-faces)
            result-faces (cdr result-faces)
            lineno (1+ lineno)))
    (cons t "Fontification check passed")))
```