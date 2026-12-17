# 設計のルール

## 層構成と依存の向き

```
Presentation → UseCase → Interface(Domain) ← Repository(Data)
```

| 層 | 責務 | 依存してよいもの |
|---|---|---|
| Presentation(ユーザーインターフェース層) | SwiftUI の View、`@Observable` の ViewModel | UseCase、Domain、SwiftUI |
| UseCase(ユースケース層) | アプリの処理の流れ、複数APIの結果の統合。外部との入出力は、Interface を呼んで行う | Domain、Foundation |
| Domain(ドメイン層) | Entity、Value、Interface | Foundation のみ |
| Data(データ層) | Repository。Interface を実装し、その処理(SwiftData、NDL / Google Books API の呼び出し、レスポンスのパース、`@Model` と Entity の変換)を行う | Domain、Foundation、SwiftData |

1. Domain は、SwiftData、SwiftUI、UIKit、VisionKit に依存しない。
2. `@Model`(SwiftData)は Data 層に閉じ込める。
3. UseCase は、Interface を呼ぶ。Repository の実装には、直接依存しない。
4. ViewModel は UseCase だけに依存し、Interface や Repository を直接使わない。
5. 依存の組み立て(DI)は、アプリターゲットの Composition Root だけで行い、UseCase に Repository(Interface の実装)を渡す。DIライブラリは使わない。

## Domain層

1. Domain 層には、**メソッドの実装を置かない**。型の定義(プロパティ、イニシャライザ)と、Interface(プロトコル)の宣言だけを置く。
2. Domain 層の型は、次の2種類に分ける。

| 種類 | 内容 |
|---|---|
| Entity | 識別子を持ち、同一性で区別するもの(例: `Book`、`Loan`) |
| Value | 値そのもので区別するもの。**Enum 型は、すべて Value として扱う**(例: `ReadingStatus`) |

3. Interface は、外部との入出力の契約をプロトコルとして宣言したもので、Domain 層に置く。Repository は、Data 層で Interface を実装する。

## 設計書

1. 設計書は `docs/design/` に置く。
2. 設計フェーズで、少なくとも次を作成する。
   - 機能一覧とユースケース一覧
   - Entity と Value の定義
   - Interface の定義と、実装する Repository の一覧
   - 外部API(NDL、Google Books)の利用仕様と、取得結果の統合方針
   - 外部APIのモックの仕様(結合テストで使う。[結合テスト](integration-test.md)を参照)
   - 画面一覧と画面遷移
   - エラーの分類と扱い
3. 実装中に設計を変更したときは、同じPRで設計書も更新する。

## 命名

| 種類 | 名前の形式 | 例 |
|---|---|---|
| UseCase | 動詞で始め、末尾に `UC` を付ける | `RegisterBookByISBNUC` |
| Interface | 末尾に `IF` を付ける | `NDLBookIF` |
| Repository | 末尾に `Repo` を付ける | `NDLBookRepo` |

1. Interface と、それを実装する Repository は、末尾を除いた部分を共通にする(`NDLBookIF` と `NDLBookRepo`)。
2. 1つの Repository は、1つの Interface を実装する。Interface が別なら、名前の共通部分も別にする(例: `GoogleBooksIF` と `GoogleBooksRepo`)。
3. SwiftData のモデルは、`〜Record` とする(例: `BookRecord`)。Entity と区別する。
