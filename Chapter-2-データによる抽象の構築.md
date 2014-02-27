### Q 2.1
```scm
(define (make-rat n d)
  (if (< d 0)
    (make-rat (* -1 n) (* -1 d))
    (cons n d)
    )
  )
```