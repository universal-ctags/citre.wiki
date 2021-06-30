## `citre-jump+`

1. Emacs has built-in xref support for Elisp,
2. You may not want to use tags file for Elisp.

Below is a command that tries `citre-jump` first, and when fail, falllback to xref. This is great for similar situations.

``` elisp
(defun citre-jump+ ()
  (interactive)
  (condition-case _
      (citre-jump)
    (error (call-interactively #'xref-find-definitions))))
```