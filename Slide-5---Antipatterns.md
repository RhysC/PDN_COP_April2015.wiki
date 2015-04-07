![Im smart](http://cdn.meme.am/instances/400x/54913323.jpg)

Hiding intent by over coding
- Service locator
- overly layered design

Making Maintenance too difficult
- Testing at a class level instead of testing the functionality we want. Look at your test - do they mean anything? Test like Service layer calls the Business layer, BL calls the DAL are pointless. 


(Emotional) Security by obscurity
- making layers so you can test - tests should drive code, not the idea of testing. 

Boundaries lifecycle/transaction
- confusion around Unit of Work (UoW), ORM Sessions/context, lazy evaluation and object life cycle. Throw closures in the mix and its a big ol' party!
- zombie orm objects over the wire... and then reattaching * shakes head *

Parallel all the things
- Often a symptom of "I think I'm smarter than I really am" and "premature optimisation" ( we should really define perf criteria, test, then improve if required)

Build a Framework
- yes, once in a blue moon there is a time to build a framework. But you should almost always EXTRACT a framework from existing code that is working well and you want to reproduce.  

![clippy](http://www.globalnerdy.com/wordpress/wp-content/uploads/2008/12/yagni-development-assistant-3.gif)

