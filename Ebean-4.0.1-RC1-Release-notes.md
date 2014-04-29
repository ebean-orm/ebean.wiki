_**27th April 2014**_

avaje-ebeanorm 4.0.1-RC1 has been released.  To use this release you **MUST** use the new agent/mavenenhancer.

### avaje-ebeanorm 4.0.1-RC1
```xml
    <dependency>
      <groupId>org.avaje.ebeanorm</groupId>
      <artifactId>avaje-ebeanorm</artifactId>
      <version>[4.0.1-RC1]</version>
    </dependency>
```

### avaje-ebeanorm-agent 4.1.2
```xml
    <dependency>
      <groupId>org.avaje.ebeanorm</groupId>
      <artifactId>avaje-ebeanorm-agent</artifactId>
      <version>[4.1.2]</version>
    </dependency>
```

### avaje-ebeanorm-mavenenhancer 4.1.2
```xml
      <!-- Build time enhancement -->
      <plugin>
        <groupId>org.avaje.ebeanorm</groupId>
        <artifactId>avaje-ebeanorm-mavenenhancer</artifactId>
        <version>4.1.2</version>
        <configuration>
          <packages>org.test.domain.**</packages>
          <transformArgs>debug=1</transformArgs>
        </configuration>
      </plugin>
```


### Git Branches
The v4 code has been merged into master.  If you need to patch v3 let me know but we will need to branch off a tag etc.


### Enhancement change
The big deal with this release is the change to the enhancement and how each bean knows which properties are loaded/changed. This is now held in a boolean[] (rather than Set<String>). This change effected pretty much every part of the internals (lots of work) but has simplified a lot of those internals as the bean itself does the work of knowing what is loaded. It also has the effect of making embedded beans much better and paves the way for some JPA2 features for embedded beans like collections off embedded beans. Personally I am very happy with this change.


### ConcurrencyMode.ALL is gone
So updates without a version property have no optimistic locking check. 


### Stateless Updates
With the enhancement change the beans now 'know' what properties have been set on themselves and consequently the update() methods have been simplified removing the parameter Set<String> updatedProperties  (breaking API change).  This does mean stateless updates are now very simple:

```java
Customer customer = new Customer();
customer.setId(123);
customer.setName("update the name");

// Ebean knows just to update the name. It updates any properties that 
// were set via setters or constructor.
// If the version property is not set this uses ConcurrencyMode.NONE
ebeanSever.update(customer);

```
... and this works for complex graphs with cascade save on the relationships (Big thanks Wobu for the good test cases here).


### Deprecating findPagingList()
https://github.com/ebean-orm/avaje-ebeanorm/issues/96

findPagingList() provides features it probably never should have had - fetch ahead being one and the other being the ability to get the next page and iterate lots of pages of results using it.

For large queries findIterate() and findVisit() are much more efficient for databases and on the application side (memory consumption etc). These are features I now believe findPagingList() should never have had and unfortunately they encourage some users to do the wrong thing.

I'm going to deprecate findPagingList() and replace it with a findPagedList() that specifically does not provide fetch ahead or 'next page' features. It will basically be a nice way to combine a findList() query that uses firstRow/maxRows with findFutureRowCount().  We will keep findPagingList() around to allow people time to migrate to findPagedList() and it's reduced feature set.  Once findPagingList() is removed then I can simplify some more of the internals.



### Deprecating Query findFutureList() and SqlQuery findFutureList()
https://github.com/ebean-orm/avaje-ebeanorm/issues/95

Note that there IS really good value in findFutureRowCount() and findFutureIds() so these are staying. However, the value of findFutureList() is marginal and I'm looking to remove it and simplify some more internals in the process. These will stay around with findPagingList() for a little while and then be removed.



### Next Steps
Although RC1 is a "release candidate" it is solid enough to be considered a full release. If people check it out that would be great. There are a few issues in github still to resolve. In addition I need to review issues in the old bug system and transfer them across to github. I am also aware of some test cases with inheritance hierarchies that will be submitted soon.  



### Changes in this release
You can see the specific changes at - https://github.com/ebean-orm/avaje-ebeanorm/issues?milestone=6&state=closed


Please take a note of the Breaking API changes included below.

The change I suspect will hurt most people is that BeanPersistRequest.getOldValues() has been replaced by getUpdatedValues(). The enhancement change meant that we no longer hold the old values as a bean.  If this API change is going to be a problem then let me know. 