# その他、ＣＳＶ向けの処理

## ファイルがBOM付きかチェックする。
  **org.yipuran.csv.CsvUtil**
```java
public static boolean isBOMutf8(File file)
```

## InputStreamがBOM付きかチェックする。
  **org.yipuran.csv.CsvUtil**
```java
public static boolean isBOMutf8(InputStream in)
```
**InputStream 再利用化、ただし、mark/reset support のInputStreamでなければならない**


## OutputStream に BOMを出力する
**org.yipuran.csv.BOMfunction**
```java
public static void push(OutputStream out) throws IOException
```


## BOMが先頭に付いた文字列のBOMを除去する
**org.yipuran.csv.BOMfunction**
```java
public static String chop(String str)
```

## 文字列がBOM付き文字であるか返す
**org.yipuran.csv.BOMfunction**
```java
public static boolean match(String str)
```
---
## [ＣＳＶ書込み](csvwrite)
