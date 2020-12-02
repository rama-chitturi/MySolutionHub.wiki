* TestNG groups run in order of alphabet in ascending order

* TestNG groups dont run duplicate testcases. 

*  TestNG groups run on priority=0 by default.
groups takes it priority as 0, like 

`@Test(groups = {"char"})`
`public void method()`
`{`
`System.out.println("method, group, no defined priority")`
`}`

`@Test(priority=1)`
`public void method2()`
`{`
`System.out.println("method2, no group,  priority value =1")`
`}`

The output will be:

method, group, no defined priority

method2, no group, priority value =1