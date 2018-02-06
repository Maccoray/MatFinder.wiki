# Memory rule

Android memory test is so bored,because we only can analyze many records from a hprof file which dumped by ddms.It's different with PC(windows or linux,we can use free,top...or some rss curves to find memory problem).Android memory have so many items with base on gc path,so you must know which item(or object) by which gc path in which case is inappropriate,it should be released but still be remained.So you need know these memory rule for Android app memory test work.

By the way,if you have many memory rule in your head or notebook,you test will be that looking for a memory item(Object) and then looking for the rule in your head.That's too low!So you can take the rule to a config file,and after parsing a hprof file,analyzing it using for that config file automatically and then you only need to see the breaked rule records.That config file is MatFinder-MemoryRule.

How to create



How to use