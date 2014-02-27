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

### Q 1.7
* 非常に小さい数の場合

1E-100の平方根(10E-50)の近似計算を初期値1E-10から始めるとする。
初期値に対するgood-enoughは#tなので、1E-10が結果として得られてしまう。
これは近似の精度として悪い。

* 非常に大きい数の場合

3の平方根の近似として1.7320508はgood-enoughである。ところが
3E100の平方根の近似として1.7320508E50はgood-enoughではない。
そこでさらなる近似計算を行うことになるが、計算精度104桁以上で取り扱わないと近似誤差が0.001以下になることはない。
計算精度がそこまで高くない場合、無限ループに陥る

*  ある繰返しから次へのguessの変化に注目し, 変化が予測値に 比べ非常に小さくなった時に止める
```scm
(define (good-enough? guess next-guess x)
  (< (/ (abs (- guess next-guess)) x) 0.001))
(define (sqrt-iter guess x)
  (if (good-enough? guess (improve guess x) x)
    guess
    (sqrt-iter (improve guess x)
               x)))
```
上の`good-enough?`は非常に小さい数の場合、うまくいく。
```
gosh> (sqrt-iter 1e-10 1e-100)
1.0e-50
```
大きな数の場合うまくいかない
```
gosh> (sqrt-iter 1 3e100)
5.859375e97
```

### Q 1.8
`improve`関数を次のように書き換えれば良い。
```scm
(define (improve guess x)
  (/ (+ (/ x (square guess)) (* 2 guess)) 3)
  )
```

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

### Q 1.10
```
gosh> (define (A x y) (cond ((= y 0) 0) ((= x 0) (* 2 y)) ((= y 1) 2) (else (A (- x 1) (A x (- y 1))))))
A
gosh> (A 1 10)
1024
gosh> (A 2 4)
65536
gosh> (A 3 3)
65536
```
`n < 2`のとき
```
A(k,0) = 0
A(k,1) = 2
```
`n >= 2`のとき
```
A(0,n) = 2n
A(1,n) = A(0, A(1, n-1)) = 2A(1, n-1) = ... = 2^n
A(2,n) = A(1, A(2, n-1)) = 2^(A(2, n-1)) = 2^(2^(2^(....2))) [n個の指数] = 2↑n (↑: クヌースの矢印)
A(3,n) = A(2, A(3, n-1)) = 2↑(A(3, n-1)) = 2↑(2↑(A(3, n-2))) = .... = 2↑↑n
A(k,n) = 2 ↑^k n 
```
よって一般に`A(k,n) = 2 ↑^k n`

### Q 1.11
* 再帰的プロセス
```scm
(define (func n)
  (cond ((< n 3) n)
        (else (+ (func (- n 1)) (* 2 (func (- n 2))) (* 3 (func (- n 3)))))
  )
)
```
* 反復的
```scm
(define (func n)
  (define (func-iter a b c count)
    (if (= count 0)
      a
      (func-iter b c (+ (* 3 a) (* 2 b) (* 1 c)) (- count 1))
      )
    )
  (func-iter 0 1 2 n)
  )
```

### Q 1.12
```
1 0 0 0 0 ...
1 1 0 0 0 ...
1 2 1 0 0 ...
1 3 3 1 0 ...
1 4 6 4 1 ...
1 5 ...
```
のような三角行列の要素を求める問題に等しい。
```scm
(define (pascal row col)
  (cond ((= col 1) 1)
        ((< row col) 0)
        (else (+ (pascal (- row 1) (- col 1)) (pascal (- row 1) col)))
        )
  )
```

### Q 1.13
* https://github.com/takkyuuplayer/sicp/blob/master/1-13.pdf

### Q 1.14
グラフは略

* スペース数のオーダー

自分の再起元が何かさえ知っていれば計算可能なので、木の深さに等しい。
よってΘ(a)

* ステップ数のオーダー
```
T(a, k) := cc(a, k)のステップ数のオーダーとする。

T(a, 1) = Θ(a)
T(a, 2) = T(a, 1) + T(a - 5, 2) = T(a, 1) + T(a-5, 1) + T(a-10, 1) = ...
        = T(a, 1) + ... + T(a-5k, 1) (s.t. 5(k-1) < a <= 5k)
        = (a/5)Θ(a) = Θ(a^2)
T(a, 3) = T(a, 2) + T(a - 10, 3) = .... = (a/10)Θ(a^2) = Θ(a^3)
...
T(a, 5) = Θ(a^5)
```
* [Bill the Lizard: SICP Exercise 1.14: Counting change](http://www.billthelizard.com/2009/12/sicp-exercise-114-counting-change.html)

### Q 1.30
```scm
(define (sum2 term a next b)
  (define (iter a result)
    (if (< b a)
      result
      (iter (next a) (+ result (term a)))))
    (iter a 0))
```

### Q 1.34

```scm
(f f)
-> (f 2)
-> (2 2)
```
でエラー。