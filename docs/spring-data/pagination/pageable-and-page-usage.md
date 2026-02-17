```md
# Pageable / PageRequest / Page  
― 読み上げ用・説明スクリプト ―

今日は、Spring Dataにおける  
**Pageable・PageRequest・Page の関係**について整理します。

まず、この3つの役割を一言でまとめます。

- **Pageable** は「どう取得するか」という指定です。
- **PageRequest** は、その指定を具体的に作るクラスです。
- **Page** は、実際に取得した結果です。

---

## ① Pageableとは何か

Pageableは **インターフェース** です。

ここが重要です。

Pageableは、

- 何ページ目を取得するのか
- 1ページに何件取得するのか
- どの順番で並び替えるのか

といった「取得条件」を表します。

ただし、Pageableはインターフェースなので  
**それ自体はインスタンス化できません。**

つまり、「設計図」だけの状態です。

---

## ② PageRequestとは何か

そこで登場するのが **PageRequest** です。

PageRequestは、

> Pageableを実装した具体的なクラス

です。

つまり、

```

PageRequest implements Pageable

````

という関係になっています。

例えば、次のコードです。

```java
Pageable pageable = PageRequest.of(0, 20);
````

これは、

* 0ページ目（＝1ページ目）
* 1ページあたり20件

という条件を持った
**PageRequestオブジェクトを作っているだけ**です。

ここではまだデータは取得していません。

「こういうページをください」という
**リクエスト条件を作っているだけ**です。

---

## ③ 実際にデータを取得するのは誰か

実際にデータを取得するのは
**Repositoryです。**

```java
Page<CashCard> page = repository.findAll(pageable);
```

このときの流れはこうです。

1. PageRequestで取得条件を作る
2. それをRepositoryに渡す
3. RepositoryがDBにアクセスする
4. 結果をPage型で返す

---

## ④ Pageとは何か

Pageは **インターフェース** です。

これは「取得結果」を表します。

Pageの中には、

* 実際のデータ（getContent）
* 総件数（getTotalElements）
* 総ページ数（getTotalPages）
* 次ページがあるか（hasNext）

などが含まれています。

つまりPageは、

> データ本体 + ページ情報

をまとめたオブジェクトです。

---

## ⑤ 全体の関係まとめ

関係性を図にするとこうなります。

```
PageRequest（Pageableの実装）
        ↓
Repositoryに渡す
        ↓
DBから取得
        ↓
Page（結果）
```

ポイントは、

* Pageableは「指定」
* PageRequestは「指定の具体化」
* Pageは「結果」

という役割の違いです。

---

## ⑥ なぜPageableを引数にするのか

Repositoryのメソッドはこうなっています。

```java
Page<T> findAll(Pageable pageable);
```

ここでPageRequest型ではなく
**Pageable型を受け取る**理由は、

> 実装に依存させないためです。

もし将来、別のPageable実装があっても
Repository側は変更不要になります。

これは「インターフェースに依存する設計」という
オブジェクト指向の基本原則です。

---

## ⑦ Controllerでの自動生成

Controllerでは、次のように書けます。

```java
@GetMapping
public ResponseEntity<Page<CashCard>> findAll(Pageable pageable)
```

この場合、

```
GET /cashcards?page=0&size=10&sort=amount,desc
```

のようなURLを送ると、

Springが自動的に

* page
* size
* sort

を解析して、

内部的にPageRequestを生成してくれます。

つまり、

> 自分でPageRequestを書かなくても良い場合もある

ということです。

---

## ⑧ 最後に重要ポイント

整理します。

* Pageableはインターフェース
* PageRequestはPageableの実装
* Pageは取得結果
* PageRequestは「データを取る」のではなく「条件を作る」
* 実際に取得するのはRepository
* ControllerではSpringが自動生成できる

この構造が理解できると、
Spring Dataのページングはかなりクリアになります。

---

以上が、Pageable / PageRequest / Page の説明です。

```
```
