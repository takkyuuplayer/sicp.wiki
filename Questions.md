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

### Q 2.7

```scm
(define (upper-bound x)
  (max (car x) (cdr x)))
(define (lower-bound x)
  (min (car x) (cdr x)))
```

### Q 2.8
2つの区間をA, Bとして `A - B = {a-b| a ∈ A, b ∈ B}` と考えられる。
```scm
(define (sub-interval A B)
  (let ((upper (- (upper-bound A) (lower-bound B)))
        (lower (- (lower-bound A) (upper-bound B))))
       (make-interval upper lower)
  ))
```

### Q 2.9
区間Aの中央値をc_a, 幅をw_aで表す時、 `A={c_a+x| abs(x) <= w_a }`と書ける。
```
A±B = {(c_a+x)±(c_b+y) | abs(x) <= w_a, abs(y) <= w_b}
    = {(c_a±c_b) + (x±y) | abs(x) <= w_a, abs(y) <= w_b}
max(A±B) - min(A±B) = max(x±y) -min(x±y) = 2(abs(w_a)+abs(w_b))
```
より A±B の幅はA,Bの幅だけで書ける。

```
AB = {(c_a+x)(c_b+y) | abs(x) <= w_a, abs(y) <= w_b}
max(AB)-min(AB) = max(c_a*y+c_b*x+xy)-min(c_a*y+c_b*x+xy)
```
よりABの幅は中央値にも依存する。割り算も同様の計算をすれば中央値に依存することが分かる。

### Q 2.10
```scm
(define (div-interval x y)
  (if (and (<= (lower-bound y) 0) (<= 0 (upper-bound y)))
      "error"
      (mul-interval x
                (make-interval (/ 1.0 (upper-bound y))
                               (/ 1.0 (lower-bound y))))
  ))

(define A (make-interval 3 5))
(define B (make-interval 1 -2))

(print (div-interval A B))
```

### Q 2.11
9パターンは全部で下記
```
[+, +]*[+, +] -> [+, +]
[+, +]*[-, +] -> [-, +]
[+, +]*[-, -] -> [-, -]
[-, +]*[+, +] -> [-, +]
[-, +]*[-, +] -> [-, +]
[-, +]*[-, -] -> [-, +]
[-, -]*[+, +] -> [-, -]
[-, -]*[-, +] -> [-, +]
[-, -]*[-, -] -> [+, +]
```
```scm
(define (mul-interval2 x y)
  (let ((xl (lower-bound x))
        (xu (upper-bound x))
        (yl (lower-bound y))
        (yu (upper-bound y)))
  (cond ((and (<= 0 xl) (<= 0 yl))          (make-interval (* xl yl) (* xu yu)))
        ((and (<= 0 xl) (< yl 0) (<= 0 yu)) (make-interval (* xu yl) (* xu yu)))
        ((and (<= 0 xl) (< yu 0))           (make-interval (* xu yl) (* xl yu)))
        ((and (< xl 0) (<= 0 xu) (<= 0 yl)) (make-interval (* xl yu) (* xu yu)))
        ((and (< xl 0) (<= 0 xu) (< yl 0) (<= 0 yu))
            (make-interval (min (* xu yl) (* xl yu)) (max (* xl yl) (* xu yu))))
        ((and (< xl 0) (<= 0 xu) (< yu 0))  (make-interval (* xu yl) (* xl yl)))
        ((and (< xu 0) (<= 0 yl))           (make-interval (* xl yu) (* xu yl)))
        ((and (< xu 0) (< yl 0) (<= 0 yu))  (make-interval (* xl yu) (* xl yl)))
        ((and (< xu 0) (< yu 0))            (make-interval (* xl yl) (* xu yu)))
  )))
```

### Q 2.12
```scm
(define (make-center-percent c p)
  (make-interval (- c (* c p)) (+ c (* c p))
  ))

(define (percent A)
  (/ (- (upper-bound A) (center A)) (center A))
  )
```

### Q 2.13
`A={a+x | abs(x) <= a*p, p << 1}`, `B={b+y | abs(y) <= b*q, q << 1}`のとき

```
AB = {(a+x)(b+y) | abs(x) <= a*p, p << 1, abs(y) <= b*q, q << 1}
   = [ab(1-p)(1-q), ab(1+p)(1+q)]
   = ab * {(1+pq) + z | abs(z) <= p+q }
```
ここで pq は 1 に比べて無視できるので、相対誤差は近似的に`p+q`

e.g.)
```scm
(define A (make-center-percent 1 0.001))
(define B (make-center-percent 2 0.005))

(define AB (mul-interval A B))
(print (percent AB)) ; 0.005999970000150005
```

### Q 2.14
```scm
(define A (make-center-percent 100 0.001))
(define B (make-center-percent 200 0.5))

(print (center  (par1 A A))) ; 50.000200000199996
(print (percent (par1 A A))) ; 0.0029999920000238554
(print (center  (par2 A A))) ; 50.0
(print (percent (par2 A A))) ; 9.999999999999432e-4
(print (center  (par1 A B))) ; 87.59693518341275
(print (percent (par1 A B))) ; 0.7149585455442347
(print (center  (par2 A B))) ; 62.515611717380814
(print (percent (par2 A B))) ; 0.20059988023995204
```

### Q 2.15
実際にコンピュータ上で求めている区間が、下記のように`par1`と`par2`で異なっている。
```
par1 = { (r_1+x)(r_2+y)/((r_1+z) + (r_2+w)) | abs(x) <= w_1, abs(y) <= w_2, abs(z) <= w_1, abs(w) <= w_2 } 
par2 = { 1/(1/(r_1+x) + 1/r_2+y)) | abs(x) <= w_1, abs(y) <= w_2 } 
```
本来不定な値は抵抗の数と同じ2個のみのはずだが、par1では4つ不定な値がある。その分`par1`は`par2`に比べ悪い。

### Q 2.16

> 一般に等価な式が異る答になる理由を説明せよ。

幅のある区間について、加法・乗法の逆元は存在しない(下記リンク参考)。 つまりAが幅のある区間の時、A/A が単位元(=[1,1])にならない。よって ある区間 F に A/A をかけた結果は異なるものとなる。

> この欠点のない区間算術演算パッケージを工夫することは出来るか. あるいはこれは不可能な仕事か.

不可能。同種の不定量が複数回現れないように式変形できるものを除けば、ずれが生じる。
`par1 = { (r_1+x)(r_2+y)/((r_1+x) + (r_2+y)) | abs(x) <= w_1, abs(y) <= w_2}`
のように、同種の不定量が複数回現れないように近似計算をすることは可能かもしれないが、一般の関数の最大・最小をコンピュータで厳密に求めることはできない。

* 参考
    * [SICP 2.16 interval-arithmetic (scheme)](http://stackoverflow.com/questions/14130878/sicp-2-16-interval-arithmetic-scheme)
    * [区間演算](http://yebisu.cc.kyushu-u.ac.jp/~watanabe/LECTURE/INA/04.pdf)

### Q 2.18

```scm
(define (ignore-last list2)
  (if (= (length list2) 1)
    (list)
    (cons (car list2) (ignore-last (cdr list2)))
    ))

(define (my-reverse list1)
  (cons (last-pair list1)
        (if (= (length list1) 1)
          (cdr list1)
          (my-reverse (ignore-last list1))
          )))

(print (ignore-last (list 1 4 9 16 25)))
(print (my-reverse (list 1 4 9 16 25)))
```

別解
```scm
(define (my-reverse-with-append list1)
  (if (null? list1)
    (list)
    (append (my-reverse-with-append (cdr list1)) (list (car list1)))
    ))

(print (my-reverse-with-append (list 1 4 9 16 25)))
```

### Q 2.19
```scm
(define (cc amount coin-values)
  (cond ((= amount 0) 1)
        ((or (< amount 0) (no-more? coin-values)) 0)
        (else
          (+ (cc amount
                 (except-first-denomination coin-values))
             (cc (- amount
                    (first-denomination coin-values))
                 coin-values)))))

(define us-coins (list 25 10 5 1 50))
(define uk-coins (list 100 50 20 10 5 2 1 0.5))

(define (first-denomination coins)
    (car coins))
(define (except-first-denomination coins)
    (cdr coins))
(define (no-more? coins)
    (null? coins))

(print (cc 100 us-coins))
(print (cc 100 uk-coins))
```

### Q 2.20

```scm
(define (same-parity first . vals)
  (define (same-parity2 first list-val)
    (if (null? list-val)
      (list)
      (let ((parity (remainder first 2)))
        (if (= parity (remainder (car list-val) 2))
          (cons (car list-val) (same-parity2 first (cdr list-val)))
          (same-parity2 first (cdr list-val))))
      ))
  (cons first (same-parity2 first vals))
  )

(print (same-parity 1 2 3 4 5 6 7)) ; (1 3 5 7)
(print (same-parity 2 3 4 5 6 7)) ; (2 4 6)
```

### Q 2.21

```scm
(define (square-list items)
  (if (null? items)
    ()
    (cons (* (car items) (car items))
          (square-list (cdr items)))
    ))

(print (square-list (list 1 2 3 4)))

(define (square-list items)
  (map (lambda (x) (* x x))
       items))

(print (square-list (list 1 2 3 4)))
```

### Q 2.22

```
(square-list (list 1 2 3 4) nil)
-> (square-list (list 2 3 4) (cons 1 nil))
-> (square-list (list 3 4) (cons 4 (cons 1 nil)))
```
のように、前に追加されていく。

```
(square-list (list 1 2 3 4) nil)
-> (square-list (list 2 3 4) (cons nil 1))
-> (square-list (list 3 4) (cons (cons nil 1) 4))
```
のように、前側が`cons`の入れ子になる。`list`は後ろ側。

### Q 2.23

```scm
(define (my-for-each func items)
  (if (null? items)
    ()
    ((lambda () (func (car items)) (my-for-each func (cdr items))))
  ))

(print (my-for-each (lambda (x) (newline) (display x))
             (list 57 321 81)))
```

### Q 2.24
```scm
(print (list 1 (list 2 (list 3 4)))) ; (1 (2 (3 4)))
```
### Q 2.25
```scm
(define items (list 1 3 (list 5 7) 9))
(print items)
(print (car (cdr (car (cdr (cdr items))))))

(define items (list (list 7)))
(print items)
(print (car (car items)))

(define items (list 1 (list 2 (list 3 (list 4 (list 5 (list 6 7)))))))
(print items)
(print (car (cdr (cadr (cadr (cadr (cadr (cadr items))))))))
```
### Q 2.26

```scm
(define x (list 1 2 3))
(define y (list 4 5 6))
(append x y) ; (1 2 3 4 5 6)
(cons x y)   ; ((1 2 3) 4 5 6) 
(list x y)   ; ((1 2 3) (4 5 6)) 
```
`(cons 1 x) -> (1 2 3 4)`だから、`1=y`が代入された形。

### Q 2.27
```scm
(define (my-reverse-with-append list1)
  (if (null? list1)
    (list)
    (append (my-reverse-with-append (cdr list1)) (list (car list1)))
    ))

(define (deep-reverse items)
  (if (pair? items)
    (append (map my-reverse-with-append (cdr items))
          (list (my-reverse-with-append (car items))))
    items
    ))

(define x (list (list 1 2) (list 3 4)))
(print (deep-reverse x))
```

### Q 2.28
```scm
(define (fringe tree)
  (if (pair? tree)
    (let ((fcar (fringe (car tree)))
          (fcdr (fringe (cdr tree))))
        (append (if (pair? fcar) fcar (list fcar))
            fcdr ))
    tree
    ))

(define x (list (list 1 2) (list 3 4 (list 5 6))))
(print (fringe x))
(print (fringe (list x x)))
```

### Q 2.29

```scm
(define (make-mobile left right)
    (list left right))
(define (make-branch length structure)
    (list length structure))

(define mob
    (make-mobile
      (make-branch 4 (make-mobile
                       (make-branch 2 5)
                       (make-branch 5 2)))
      (make-branch 7 (make-mobile (make-branch 3 1)
                                  (make-branch 2 3)))
      ))

; a)
(define (left-branch mobile)
  (car mobile))
(define (right-branch mobile)
  (car (cdr mobile)))
(define (branch-length branch)
  (car branch))
(define (branch-structure branch)
  (car (cdr branch)))

(print (left-branch mob))
(print (right-branch mob))
(print (branch-length (left-branch mob)))
(print (branch-structure (left-branch mob)))

; b)
(define (branch-weight branch)
  (if (pair? (branch-structure branch))
    (total-weight (branch-structure branch))
    (branch-structure branch)))
(define (total-weight mobile)
  (+ (branch-weight (left-branch  mobile))
     (branch-weight (right-branch mobile))
  ))

(print (total-weight mob))

; c)
(define (balanced? mobile)
  (define (torque branch)
    (* (branch-length branch) (branch-weight branch)))
  (if (pair? mobile)
    (let ((left (left-branch mobile)) (right (right-branch mobile)))
        (and (= (torque left) (torque right))
             (balanced? (branch-structure left))
             (balanced? (branch-structure right))))
    #t
    ))

(print (balanced? mob))
(define mob
    (make-mobile
      (make-branch 4 (make-mobile
                       (make-branch 1 1)
                       (make-branch 1 1)))
      (make-branch 2 (make-mobile (make-branch 1 2)
                                  (make-branch 1 2)))
      ))
(print (total-weight mob))
(print (balanced? mob))

; d)
(define (make-mobile left right)
  (cons left right))
(define (make-branch length structure)
    (cons length structure))
(define (right-branch mobile)
  (cdr mobile))
(define (branch-structure branch)
  (cdr branch))

(define mob
    (make-mobile
      (make-branch 4 (make-mobile
                       (make-branch 1 1)
                       (make-branch 1 1)))
      (make-branch 2 (make-mobile (make-branch 1 2)
                                  (make-branch 1 2)))
      ))
(print (total-weight mob))
(print (balanced? mob))
```

### Q 2.30
```scm
; 2.21 を元に pair? のロジック追加
(define (square-tree items)
  (if (null? items)
    ()
    (let ((first (car items))
          (rest  (cdr items)))
      (if (pair? first)
        (append (list (square-tree first)) (square-tree rest))
        (append (list (* first first)) (square-tree rest))
    ))))

(print (square-tree
         (list 1
               (list 2 (list 3 4) 5)
               (list 6 7))))

(define (square-tree items)
  (map (lambda (x)
         (if (pair? x)
           (square-tree x)
           (* x x)
           ))
         items))

(print (square-tree
         (list 1
               (list 2 (list 3 4) 5)
               (list 6 7))))
```

### Q 2.31

```scm
(define (tree-map func items)
  (map (lambda (x)
         (if (pair? x)
           (tree-map func x)
           (func x)
           ))
         items))
(define (square-tree items)
  (tree-map (lambda (x) (* x x)) items)
  )
(print (square-tree
         (list 1
               (list 2 (list 3 4) 5)
               (list 6 7))))
```

### Q 2.32

```scm
(define (subsets s)
  (if (null? s)
    (list ()) 
    (let ((rest (subsets (cdr s))))
      (if (pair? rest)
        (append rest (map (lambda (x) (append (list (car s)) x)) rest))
        (car s)
        )
        )))

(print (subsets (list 1 2 3)))
```
`冪集合(A) = {a, φ} × 冪集合(A\{a})`より。 (×は直積)
`rest = φ × 冪集合`, `map = {a} × 冪集合` に相当。

### Q 2.33
```scm
(define (my-append seq1 seq2)                    
     (accumulate cons seq1 seq2))                
                                                 
(define (my-length sequence)                     
  (accumulate (lambda (x y) (+ 1 y)) 0 sequence))
```

### Q 2.34
```scm
(define (horner-eval x coefficient-sequence)      
  (accumulate (lambda (this-coeff higher-terms)   
                (+ this-coeff (* x higher-terms)))
              0                                   
              coefficient-sequence))
```

### Q 2.35
```scm
(define (count-leave sequence)                            
  (accumulate (lambda (x memo)                            
                (+ (if (pair? x) (count-leave x) 1) memo))
              0                                           
              (map (lambda (x) x) sequence)
```

### Q 2.36
```scm
(define (accumulate-n op init seqs)               
  (if (null? (car seqs))                          
    (list)                                        
    (cons (accumulate op init (map car seqs))     
          (accumulate-n op init (map cdr seqs)))))
```

### Q 2.42
```scm
(define (adjoin-position row col rest)
  (append rest (list (list row col))))

(define (getK k l)
    (if (< k 2) (car l) (getK (- k 1) (cdr l))))
(define (getUntilK k l)
    (if (> k 1) (cons (car l) (getUntilK (- k 1) (cdr l))) ()))
(define (non-safe? position1 position2)
  (let ((row1 (car position1))
        (col1 (cadr position1))
        (row2 (car position2))
        (col2 (cadr position2)))
    (or (= row1 row2)
        (= (- row2 row1) (- col2 col1))
        (= (- row2 row1) (- col1 col2))
      )
    ))
(define (safe? k positions)
  (let
    ((last (getK k positions)) (rest (getUntilK k positions)))
    (= 0 (length (filter (lambda (position) (non-safe? last position)) rest)))
    ))

(define sample-roq (list (list 2 1) (list 4 2) (list 1 3)))
(define p1 (adjoin-position 1 4 sample-roq))
(define p2 (adjoin-position 2 4 sample-roq))
(define p3 (adjoin-position 3 4 sample-roq))
(define p4 (adjoin-position 4 4 sample-roq))

(print (safe? 4 p1))
(print (safe? 4 p2))
(print (safe? 4 p3))
(print (safe? 4 p4))

(define empty-board ())
(print (queens 4))
(print (length (queens 6)))
```

# 2.3 
## 2.3.2 記号微分 

* 表現: `2x+1`の算術式に対し, リストとしての表現が
```scm
'(+ (* 2 x) 1)
```
とか
```scm
'(2 * x + 1)
```
とか考えられる。

* 述語
    * `variable?`, `sum?`, `product?`など
* 選択子
    * `add***`, `multipli***` など
* 構成子
    * `make-***`