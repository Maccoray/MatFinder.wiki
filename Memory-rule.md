# Memory rule

Android memory test is so bored,because we only can analyze many records from a hprof file which dumped by ddms.It's different with PC(windows or linux,we can use free,top...or some rss curves to find memory problem).Android memory have so many items with base on gc path,so you must know which item(or object) by which gc path in which case is inappropriate,it should be released but still be remained.So you need know these memory rule for Android app memory test work.

By the way,if you have many memory rule in your head or notebook,you test will be that looking for a memory item(Object) and then looking for the rule in your head.That's too low!So you can take the rule to a config file,and after parsing a hprof file,analyzing it using for that config file automatically and then you only need to see the breaked rule records.That config file is MatFinder-MemoryRule.

# How to create

If you have installed MatFinder into Eclipse,you can call the menu Window->Show view->Other...->Finder Views->Memory rules view to show the view for creating a MatFinder-MemoryRule file.

Click NewConfig...,name "MemoryRulesConfig" in save file dialog,click save or OK.Then you will see a list view showing,and there are ActivityRule,BitemapRule,ClassRule,CompareRule,GCWhiteNode,SameByteRules in it.Right click BitemapRule and Add,fill rule name(only a tag) with any one you like,fill device name(only a tag) with any one you like,fill BitmapWidth<(if bitmap width bigger than it will break this rule) with 60,fill BitmapHeight<(if bitmap height bigger than it will break this rule) with 60,fill neeaGCPath with True.

Click Save.

OK,you have already created a MatFinder-MemoryRule file.

How to use

Click the toolbar button on hprof editor view top which from "Open Query Browser" to "FinderRule->Run Memory Rules".

-c MatFinder-MemoryRule file path

-o output file path

Click Finish,then there are "BitmapBreakList.csv" and "GCPaths.xml" in output file path.

Or you can using MatFinder HelloWorld's CMD run(https://github.com/Maccoray/MatFinder/wiki).

