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

This requires [lexical binding](https://www.gnu.org/software/emacs/manual/html_node/elisp/Lexical-Binding.html) to work.

## Combine completions from Citre and lsp

This is a `completion-at-point-function` that tries lsp first, and if no completions are given, try Citre.

```elisp
(defun lsp-citre-capf-function ()
  "A capf backend that tries lsp first, then Citre."
  (let ((lsp-result (lsp-completion-at-point)))
    (if (and lsp-result
             (try-completion
              (buffer-substring (nth 0 lsp-result)
                                (nth 1 lsp-result))
              (nth 2 lsp-result)))
        lsp-result
      (citre-completion-at-point))))

(defun enable-lsp-citre-capf-backend ()
  "Enable the lsp + Citre capf backend in current buffer."
  (add-hook 'completion-at-point-functions #'lsp-citre-capf-function nil t))

(add-hook 'citre-mode-hook #'enable-lsp-citre-capf-backend)
```

If you use `company`, you can write a company backend for Citre, then make a "combined backend" that returns both results from lsp (by `company-capf`) and Citre (Thanks [@yyjjl](https://emacs-china.org/u/yyjjl/summary) for the tip!):

```elisp
(defun company-citre (-command &optional -arg &rest _ignored)
  "Completion backend of Citre.  Execute COMMAND with ARG and IGNORED."
  (interactive (list 'interactive))
  (cl-case -command
    (interactive (company-begin-backend 'company-citre))
    (prefix (and (bound-and-true-p citre-mode)
                 (or (citre-get-symbol) 'stop)))
    (meta (citre-get-property 'signature -arg))
    (annotation (citre-capf--get-annotation -arg))
    (candidates (all-completions -arg (citre-capf--get-collection -arg)))
    (ignore-case (not citre-completion-case-sensitive))))

(setq company-backends '((company-capf company-citre :with company-yasnippet :separate)))
```
