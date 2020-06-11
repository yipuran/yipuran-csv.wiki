# Csvprocess ＣＳＶ読込みの例外捕捉

CsvProcess 読込みメソッド(read)は、RFC4180 に沿わないＣＳＶに対して例外
ProcessingException を発生させる。
<br/>
例外発生原因となった箇所、行番号と列番号を以下のように参照することができる。
```java
}catch(ProcessingException e){
	System.err.println("error line = "+ e.getLinenumber());
	Optional.ofNullable(e.getCause())
	.filter(x->x.getClass().getSimpleName().equals("ParseException"))
	.map(x->(ParseException)x)
	.ifPresent(x->{
		System.err.println("error column = "+ x.getColumNo() );
	});
}
```
