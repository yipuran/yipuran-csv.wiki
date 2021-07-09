# yipuran-csv Wiki
yipuran-csv は、[yipuran-core](https://github.com/yipuran/yipuran-core) から分岐したプロジェクトです。

## Java-doc
[yipuran-csv-doc.zip](https://github.com/yipuran/yipuran-csv/files/6791158/yipuran-csv-doc.zip)

# CSV読込み
**org.yipuran.csv.Csvprocess を使用する**

- ヘッダ行読込み Consumer と CSV行読込み、行番号と１行リストのBiConsumer が実行する。
- ヘッダ行読込み Consumerは、 １行を List&lt;String&gt; で、CSV行読込み BiConsumer の行番号は、１始まりで、１行分は、List&lt;String&gt; 読込む。
- ヘッダ行の各列をキーとして１行について Map<String, String>で読込む方法もある。

<h2><span style="color: #cc0000">UTF-8　BOM付きＣＳＶ読込みは特別な処理をしなくても、Csvprocess は読込み可能である</span></h2>


## SJIS の CSV　(文字セットを指定)
```java
Csvprocess  process = new Csvprocess();
processor.read(new InputStreamReader(in, Charset.forName("MS932"))
, h->{
　　// ｈ= List<String> ヘッダ行
}, (i, p)->{
   // i = CSV行番号：１始まり、ヘッダを除くため
   // p = １行の List<String>
});
```
InputStream で実行する場合、
```java
Csvprocess  process = new Csvprocess();
processor.read(inputstream, Charset.forName("MS932")
, h->{
　　// ｈ= List<String> ヘッダ行
}, (i, p)->{
   // i = CSV行番号：１始まり、ヘッダを除くため
   // p = １行の List<String>
});
```

## UTF-8 の CSV　(文字セットを指定)
```java
Csvprocess process = new Csvprocess();
process.read(new InputStreamReader(in, StandardCharsets.UTF_8)
, h->{
　　// ｈ= List<String> ヘッダ行
}, (i, p)->{
   // i = CSV行番号：１始まり、ヘッダを除くため
   // p = １行の List<String>
});
```
InputStream で実行する場合、
```java
Csvprocess process = new Csvprocess();
process.read(inputstream, StandardCharsets.UTF_8
, h->{
　　// ｈ= List<String> ヘッダ行
}, (i, p)->{
   // i = CSV行番号：１始まり、ヘッダを除くため
   // p = １行の List<String>
});
```

## ＣＳＶヘッダ無し読込み：readNoheaderメソッド
### SJIS の CSV
```java
Csvprocess  process = new Csvprocess();
process.readNoheader(new InputStreamReader(in, Charset.forName("MS932")), (n, p)->{
    // n = 行番号（０始まり、インデックスとしてのカウント）
    // p = １行の List<String>
});
```
InputStream で実行する場合、
```java
Csvprocess  process = new Csvprocess();
process.readNoheader(inputstream, Charset.forName("MS932"), (n, p)->{
    // n = 行番号（０始まり、インデックスとしてのカウント）
    // p = １行の List<String>
});
```

### UTF-8 の CSV
```java
Csvprocess  process = new Csvprocess();
process.readNoheader(new InputStreamReader(in, StandardCharsets.UTF_8), (n, p)->{
    // n = 行番号（０始まり、インデックスとしてのカウント）
    // p = １行の List<String>
});
```
InputStream で実行する場合、
```java
Csvprocess  process = new Csvprocess();
process.readNoheader(inputstream, StandardCharsets.UTF_8, (n, p)->{
    // n = 行番号（０始まり、インデックスとしてのカウント）
    // p = １行の List<String>
});
```

## ヘッダ行の各列をキーとして１行について Map<String, String> の読込み
### SJIS の CSV
```java
Csvprocess  process = new Csvprocess();
process.read(new InputStreamReader(in, Charset.forName("MS932")), (n, ｍ)->{
    // n = 行番号（１始まり、ヘッダを除くため）
    // m = １行の Map<String, String>
    m.entrySet().stream().forEach(e->{
      // e.getKey()    : ヘッダキー
      // e.getValue() ： 値
    });
});
```
InputStream で実行する場合、
```java
Csvprocess  process = new Csvprocess();
process.read(inputStream, Charset.forName("MS932"), (n, ｍ)->{
    // n = 行番号（１始まり、ヘッダを除くため）
    // m = １行の Map<String, String>
    m.entrySet().stream().forEach(e->{
      // e.getKey()    : ヘッダキー
      // e.getValue() ： 値
    });
});
```

### UTF-8 の CSV
```java
Csvprocess  process = new Csvprocess();
process.read(new InputStreamReader(in, StandardCharsets.UTF_8), (n, m)->{
    // n = 行番号（１始まり、ヘッダを除くため）
    // m = １行の Map<String, String>
    m.entrySet().stream().forEach(e->{
       // e.getKey()    : ヘッダキー
       // e.getValue() ： 値
    });
});
```
InputStream で実行する場合、
```java
Csvprocess  process = new Csvprocess();
process.read(inputStream, StandardCharsets.UTF_8, (n, m)->{
    // n = 行番号（１始まり、ヘッダを除くため）
    // m = １行の Map<String, String>
    m.entrySet().stream().forEach(e->{
       // e.getKey()    : ヘッダキー
       // e.getValue() ： 値
    });
});
```

## 空列の扱いについて、
ＣＳＶでカンマ区切り文字の連続、もしくは区切り文字の間は空白文字しかない列について、
**Csvprocess**　は以下のルールで 列が示すString オブジェクトにする。
### デフォルトコンストラクタで、Csvprocess生成
```java
Csvprocess c = new Csvprocess();
```
**空の列は、空文字 "" として、List&lt;String>に追加される。**

### NULL変換読込み指定コンストラクタで、Csvprocess生成
```java
Csvprocess c = new Csvprocess(true);
```
**空の列は、null として、List&lt;String>に追加される。**

false を指定するのは、デフォルトコンストラクタを呼ぶのと同じ

## [CSV読込み例外捕捉](ProcessingException)

## [総称型クラス指定CSV読込み](csvobject)
---
## [ＣＳＶ書込み](csvwrite)
## [その他ユーティリティ](util)
