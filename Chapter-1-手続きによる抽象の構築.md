### Q 1.1

```
gosh> 10
10
gosh> (+ 5 3 4)
12
gosh> (- 9 1)
8
gosh> (/ 6 2)
3
gosh> (+ (* 2 4) (- 4 6))
6
gosh> (define a 3)
a
gosh> (define b (+ a 1))
b
gosh> (+ a b (* a b))
19
gosh> (= a b)
#f
gosh> (if (and (> b a) (< b (* a b))) b a)
4
gosh> (cond ((= a 4) 6) ((= b 4) (+ 6 7 a)) (else 25))
16
gosh> (+ 2 (if (> a b) b a))
5
gosh> (* (cond ((> a b) a) ((< a b) b) (else -1)) (+ a 1))
16

```

### Q 1.2

```scm
(/ (+ 5 4 (- 2 (- 3 (+ 6 (/ 4 5)))))
   (* 3 (* (- 6 2) (- 2 7)))
)
```

### Q 1.3
```scm
(define (>= a b) (or (> a b) (= a b)))

(define (func a b c)
  (cond ((and (>= a c) (>= b c)) (+ (* a a) (* b b)))
        ((and (>= b a) (>= c a)) (+ (* b b) (* c c)))
        (else (+ (* c c) (* a a)))
        )
  )
```

### Q 1.4
b > 0 のときは
```
(a-plus-abs-b a b)
-> ((if (> b 0) + -) a b))
-> (+ a b)
-> a + b 出力
```
b <= 0 のときは
```
(a-plus-abs-b a b)
-> ((if (> b 0) + -) a b))
-> (- a b)
-> a - b 出力
```
### Q 1.5

正規順序の場合
```
(test 0 (p))
-> (if (= 0 0) 0 (p))
-> 0 出力
```

作用的順序の場合は
```
(test 0 (p))
-> (test 0 (p))
-> (test 0 (p))
....
```
の無限ループとなって出力がない。なおSchemaは出力が無いので作用的順序の模様。

### Q 1.6
Schemaは作用的順序であり、operandを先に評価する。なので十分な精度の近似値が求まった後も近似計算を続けてしまう。
```
(sqrt-iter 3 9)
-> (new-if (good-enough? 3 9) 3 (sqrt-iter (improve 3 9) 9)))
-> (new-if #t 3 (sqrt-iter 3 9)))
-> (new-if #t 3 (new-if (good-enough? 3 9) 3 (sqrt-iter (improve 3 9) 9)))))
```
このように無限ループに陥る。

### Q 1.9
前者は再起的
```
(+ 4 5)
-> (if (= 4 0) 5 (inc (+ (dec 4) 5))))
-> (inc (+ (dec 4) 5))
-> (inc (+ 3 5))
-> (inc (inc (+ 2 5)))
-> (inc (inc (inc (+ 1 5))))
-> (inc (inc (inc (inc (+ 0 5)))))
-> (inc (inc (inc (inc (if (= 0 0) 5 (inc (+ (dec 0) 5))))))))
-> (inc (inc (inc (inc 5)))
```
後者は反復的
```
(+ 4 5)
-> (if (= 4 0) b (+ (dec 4) (inc 5))))
-> (+ (dec 4) (inc 5))
-> (+ 3 6)
-> (+ 2 7)
-> (+ 1 8)
-> (+ 0 9)
-> (if (= 0 0) 9 (+ (dec 0) (inc 9))))
-> 9
```
