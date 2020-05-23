# ＣＳＶ書込み
CSV生成対象のString配列のリスト、Stringリストのリストすなわち、List&lt;List&lt;String&gt;&gt;
　に対して、
**java.util.function.Supplier** を使った、
以下、３種類の CSV書込みインターフェースがある。

- CsvCreator : String配列のリストを返す Supplier を指定して書込み実行
- CsvwriteArrayStream : String配列のリストのストリームを返す Supplier を指定して書込み実行
- CsvwriteListStream : List&lt;List&lt;String&gt;&gt;のLng&gt;のストリームを返す Supplier を指定して書込み実行

上記、３種類ともに同じ書込みメソッドが用意されている。

| メソッド書式 | 目的 |
|:------|:----------|
|default public void create(OutputStream out, String charName)| 文字セット名 を指定してＣＳＶ出力|
|default public void createWithDblQuot(OutputStream out, String charName)| 文字セット名 を指定してダブルクォート括りでＣＳＶ出力|
|default public void createBomUTF8(OutputStream out)| BOM付きUTF-8 ＣＳＶ出力|
|default public void createBomUTF8WithDblQuot(OutputStream out)| BOM付きUTF-8ダブルクォート括り ＣＳＶ出力|



## CsvCreator 使用１行を表すString[] →　リストを用意

```java
List<String[]> list = new ArrayList<>();
```
list を **org.yipuran.csv.CsvCreator** の Supplier とする。
```java
CsvCreator c = ()->()->list;
```

または、list のストリームを指定するなら String[] なので、
```java
CsvwriteArrayStream c = ()->()->list.stream();
```

### 出力実行
```java
try(OutputStream out = new FileOutputStream("sample.csv")){
   c.create(out, "MS932");
}catch(Exception e){
   e.printStackTrace();
}
```
**ダブルクォートで区切って出力する場合**
```java
c.createWithDblQuot(out, "MS932");
```
### UTF-8 BOM付きのＣＳＶ出力方法
org.yipuran.csv パッケージ CsvCreator では、BOM出力機能は提供されるわけでなく、
CsvCreator の createを実行する前で **org.yipuran.util.BOMfunction** を使用して出力すことになる。
```java
List<String[]> list = new ArrayList<>();
```
```java
CsvCreator c = ()->()->list;
```
### UTF-8文字セット指定して、ＢＯＭ付きは、BOMfunction.push の実行で書込み
```java
try(OutputStream out = new FileOutputStream("sample.csv")){
   BOMfunction.push(out);
   c.create(out, "UTF-8");
}catch(Exception e){
   e.printStackTrace();
}
```
### 自動でＢＯＭ付き UTF-8文字、約束でメソッドで書込み
```java
try(OutputStream out = new FileOutputStream("sample.csv")){
   c.createBomUTF8(out);
}catch(Exception e){
   e.printStackTrace();
}
```
### 自動でＢＯＭ付き UTF-8文字、ダブルクォート約束でメソッドで書込み
```java
try(OutputStream out = new FileOutputStream("sample.csv")){
   c.createBomUTF8WithDblQuot(out);
}catch(Exception e){
   e.printStackTrace();
}
```

---
## [ＣＳＶ書込み](csvwrite)
## [その他ユーティリティ](util)
