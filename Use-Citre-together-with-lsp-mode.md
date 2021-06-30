`lsp-mode` is an Emacs package utilizing language servers.

`lsp-mode` usually does a good job indexing external libraries used by the project, which is usually not tagged in a tags file. At the same time, depends on the implementation, I've heard from `lsp-mode` users that many language servers are not good at completing or finding definitions of a symbol in the project. So, these two packages could complement each other well.

I (@AmaiKinono) myself is not a `lsp-mode` user. The below tricks are invented by other users, or confirmed by them to work.

## Use Citre xref backend as a fallback

The below advice makes Citre come to rescue when enabled xref backends can't find a definition. So, when you enable the lsp backend, this tries lsp first, then use Citre.

``` elisp
(define-advice xref--create-fetcher (:around (-fn &rest -args) fallback)
  (let ((fetcher (apply -fn -args))
        (citre-fetcher
         (let ((xref-backend-functions '(citre-xref-backend t)))
           (apply -fn -args))))
    (lambda ()
      (or (with-demoted-errors "%s, fallback to citre"
            (funcall fetcher))
          (funcall citre-fetcher)))))
```