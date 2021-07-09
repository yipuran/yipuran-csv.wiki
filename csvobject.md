# CsvObject 総称型クラス指定CSV読込み

ヘッダ付きCSVを、ヘッダ行＝生成クラスのsetterフィールド名であることを条件に総称型で指定するクラスで読込みを行う。

総称型で指定するクラスによる、読み出し BiConsumer または、Stream 生成の為に使用する。
総称型で指定するクラスは、以下の条件が必須である。
- 引数なしのコンストラクタでインスタンス生成可能であること。
- JavaBean 規則による setter を持つこと。

 対応するフィールドの型は、byte と char を除くプリミティブ型とそのラッパークラス及び、JSR-310 で提供された LocalDate, LocalDateTime, LocalTime である。

### Tips
CSVの列数 ＞ 読込み対象クラスのフィールドの数、つまりCSVが余計に列が存在してもエラーにはならないが、
CSVの列数 ＜ 読込み対象クラスのフィールドの数であることは許されずエラーになる。

## BiConsumer による読み出し
```java
CsvObject<Foo> co = new CsvObject<>();
// reader は、生成済の CSV読込みReader
co.read(reader, (i, f)->{
    // i=読み出し行番号 1 始まり、
    // f=Fooインスタンス（１行 → Foo 変換結果）
});
```
## Stream生成
```java
CsvObject<Foo> co = new CsvObject<>();
// reader は、生成済の CSV読込みReader
Stream<Foo> stream = co.read(reader);
```
## CSV１行→総称型指定クラスコンバーターの設定
CSV１行 List&lt;String&gt; を変換する Function&lt;List&lt;String&gt;, T&gt; を実行時に指定できるようにメソッドが用意されている。
```java
public void read(InputStreamReader inReader, Function<List<String>, T> converter,  BiConsumer<Integer, T> biconsumer)

public Stream<T> read(InputStreamReader inReader, Function<List<String>, T> converter)
```
## その他、読み出し補助のメソッド
以下、読込実行前に設定として実行するメソッド
#### boolean/Boolean 型読込方法の指定
CSV列、文字列から boolean 値への変換を指定
```java
public void setBooleanReader(Function<String, Boolean> function)
```
デフォルトは文字列 "true", "false"　であるが、"0", "1" のようなCSVの値を Boolean に変換する場合にこの setBooleanReader メソッドで指定しておく

#### JSR310 日付時刻型への変換方法の指定
```java
public void setLocaldateFormat(DateTimeFormatter formatter)
public void setLocaldateTimeFormat(DateTimeFormatter formatter)
public void setLocalTimeFormat(DateTimeFormatter formatter)
```
上記で任意に指定しない限り、以下の表に従って変換する
|CLASS|default formatter|
|:--|:--|
|LocalDate|ISO_LOCAL_DATE|
|LocalDateTime|ISO_LOCAL_DATE_TIME|
|LocalTime|ISO_LOCAL_TIME|

#### ブランク→null指定
",," は、null として読み込む。
```java
public void setBlanknull(boolean blankIsNull)
```
org.yipuran.csv.Csvprocess とは異なりコンストラクタで指定するのではなく、
メソッドで指定する。
