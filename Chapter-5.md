# 5 レジスタ計算機での計算

**レジスタ計算機(register machine)**
: レジスタ を操作する命令を逐次実行する

**レジスタ (registers)**
: 一組の記憶素子

## 5.1 レジスタ計算機の設計

**データパス(data paths)(レジスタと演算)図　**
: レジスタと演算を記述する図
![gcd-data-paths](http://sicp.iijlab.net/fulltext/fig501.png)

**制御器(controller)図**
: 演算を逐次実行する図
![gcd-controller](http://sicp.iijlab.net/fulltext/fig502.png)

## 5.1.1 レジスタ計算機の記述言語

**レジスタ計算機言語**
: レジスタ計算機を記述する言語
: いちいち図を書いていられないので、言語で記述する！

**データパスの記述**
```
(data-paths
  (registers
    ((name a) (buttons ((name a<-b) (source (register b)))))
    ...
  )
  (operations
    ((name a) (inputs (register a) (register b)))
    ...
  )
)
```

**制御器の記述**
```
(controller
  test-b ; label
  (test =)
  (branch (label gcd-done))
  (t<-r)
  ...
  (goto (label test-b))
gcd-done
)
```

**源(source)の記述**
: レジスタ or 定数 or 演算

## 5.1.2 計算機設計における抽象
## 5.1.3 サブルーチン
## 5.1.4 再帰を実装するためのスタックの使用
## 5.1.5 命令の要約


