# 1 手続きによる抽象の構築

**computational process**
: 計算機の中に住む抽象的な存在
: 進行しながらもう一つの抽象的な存在, データ(data) を操作する存在

**program**
: プロセスが進行する際に従う規則のパターン

**recursion equations**
: ある種の論理表現についての推論

## 1.1 プログラムの要素

:computer: **強力なプログラム言語**
: 基本式、組み合わせ法、抽象化法の３つの仕組みを持つ。

**基本式**
: 言語が関る最も単純なものを表す.

**組合せ法**
: より単純なものから合成物を作る.

**抽象化法**
: 合成物に名をつけ, 単一のものとして扱う. 

### 1.1.1 式

**組合せ (combinations)**
:  式の並びをかっこで囲んで手続きの作用を表現する式. 
: `(operator, operands...)` の形をしている。

**前置記法(prefix notation)**
: 演算子を被演算子の左に置く書き方

### 1.1.2 名前と環境

**環境(environment)**
: 名前とオブジェクトを対応付ける解釈系の記憶
: 評価が行われる文脈を提供

### 1.1.3 組合せの評価

**組み合わせの評価規則**
:
1. 組合せの部分式を評価
2. 部分式の operator を 部分式の operand に作用させる

**木構造のため込み (tree accumulation)**
: 評価規則の「値が上方へ湧き出す」形ようなもの。

**特殊形式(special forms)**
: 一般的評価規則の例外

:computer: `define`: 評価規則外。変数名に値を対応付けるだけ。組み合わせではない。

### 1.1.4 合成手続き

**手続き定義(procedure definitions)**
: 抽象化技法の１つ
: 合成演算に名前を対応づけられる i.e. **合成手続き(compound procedure)**
  
### 1.1.5 手続き作用の置換えモデル

**置換えモデル(substitution model)**
: operator, operand を定義により置き換えていく計算手法。
: 評価プロセスを形式的に考える第一歩

**正規順序の評価 (normal-order evaluation)**
: operator を先に評価し、 operandoはその値が必要になるまでを評価しない評価方法

**作用的順序の評価(applicative-order evaluation)**
: operand, operatorを評価し, 作用させる方法

### 1.1.6 条件式と述語

** :computer: 場合分け(case analysis)構文**
  ```scm
  (cond
    (predicate-1 consequent-expression-1) ; 節-1(clauses)
    (predicate-2 consequent-expression-2) ; 節-2(clauses)
    (predicate-3 consequent-expression-3) ; 節-3(clauses)
  )
  ```
  
### 1.1.8 ブラックボックス抽象としての手続き

## 1.2 手続きとその生成するプロセス
### 1.2.1 線形再帰と反復
### 1.2.2 木構造再帰
### 1.2.3 増加の程度
### 1.2.4 べき乗
### 1.2.5 最大公約数
### 1.2.6 例: 素数性のテスト

## 1.3 高階手続きによる抽象
### 1.3.1 引数としての手続き
### 1.3.2 lambdaを使う手続きの構築
### 1.3.3 一般的方法としての手続き
### 1.3.4 値として返される手続き
