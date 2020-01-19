create the file P.cs

``` C#
 class P
 {
     public int Id { get; set; }
     public int? Age { get; set; }//Age type must be int?
 }
```
test

``` C
var expr = "(Age != null) && (Id > 0)";
var context = new ExpressionContext();
var result = context.Create<P>(expr);
var flag1 = result.Func(new P { Id = 2, Age = null });
var flag2 = result.Func(new P { Id = 2, Age = 2 });
```