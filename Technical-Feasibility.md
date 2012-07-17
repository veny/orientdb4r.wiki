[[Home]]

The goal of a feasibility study is to outline and clarify the aspects connected to the technical realisation of a persistent storage for a virtual application with social network character. The persistent storage elaboration is based on:

* OrientDB graph-document database engine
* document model
* an "almost" real application domain model
* a set of use cases typical for a Web2.0 application with social aspects

Expected targets of the study are

* design strategies for domain model conversion into OrientDB classes
* set of typical SQL queries solving data mining with social character
* performance observations and recommendations


# Domain Model
![Domain Model](https://github.com/veny/orientdb4r/blob/master/fstudy/domain_model.png?raw=true)

## Legenda

**User** - a user in system
 * unit - a user belongs into one organisational unit
 * communities - a user is member of given communities
 * contacts - an ad-hoc connection to other users
 * roles - a list of roles/rights in system (USER, UNIT_ADMIN, COMMUNITY_ADMIN, CONTENT_CENSOR, ...)

**OrgUnit** - an organisational unit intended to represent hierarchical/tree structure of an organisation
* descendants - set of subordinated units

**Community** - a social group of interacting people that shares common values/hobbies

**Contact** - a typed association between users
 * type - friend, family, co-worker, enemy, ...

**Activity** - an action performed in system by a user (login, logout, reading article, renaming community, ...)
 * source - a user which performed the activity
 * communities - a set of communities where the source (user) was member in the time of activity. this is required because of 
  * community statistics have to include all action of a time frame even in case that the user is no more member of the community
  * we expect big fluctuation of members in communities
  * i know this is realy artificial businnes case, but don't forget it's feasibility study...
 * object - link to a target object the activity was in interaction with
  * login -> NULL
  * reading article -> article
  * renaming community -> community
  * likeIt on galery -> gallery

Content Types - group of entities representing a content produced by users
 * author - author of the content
 * accessible_in - users of those communities can see the content
  * e.g. ADMIN or CONTENT_CENSOR can in an management use case release the content for a given community

**Article** - an article

**Gallery** - a photo gallery

**Term** - a term/event in calendar

## Sample Object Model
![Sample1](https://github.com/veny/orientdb4r/blob/master/fstudy/sample1_object_diagram.png?raw=true)

# Version 1
## Design
* [[Technical Feasibility Design v1]]

## Performance

### HW & SW
* Computer: Intel(R) Core(TM) i7-2640M CPU @ 2.80GHz, SSD disc, 8GB RAM
* OS: Linux 3.4.4-2-ARCH #1 SMP PREEMPT Sun Jun 24 18:59:47 CEST 2012 x86_64 GNU/Linux
* JRE: Oracle Java(TM) SE Runtime Environment (build 1.6.0_33-b03)

### OrientDB
* single server orientdb-1.1.0-SNAPSHOT [Svn 6136]
* default configuration after install
* database of type 'local' (files stored on SSD)
* used REST API (no Keep-Alive connections) with Orientdb4r driver for data import
* used _console_ for querying

### Data
* Communities: 10
* OrgUnits: 12
* Users: 10 000 (0..3 communities)
* Contacts: 39 734 (0..7 pro user, average 4 pro user, symmetric distribution of types)
* ContentTypes: 10 000 (0..3 communities, symmetric distribution of classes)
* Activities: 1 000 000 (0..3 communities, symmetric distribution of types)

### Queries
* count of activities of type 0 (_login_)
 * **select count(*) from activity where type = 0**
 * 1 item(s) found. Query executed in 12.571 sec(s).
 * => **create index activity.type notunique**
 * => improvement to 2.5 sec(s).
 * ?? other performance tips?

* count of activities of type 2 (_likeit_) in last week in given community (#7:0)
 * **select count(*) from activity where type = 2 and stamp > 1341840500 and stamp < 1342445448 and communities contains #7:0**
 * Error: com.orientechnologies.orient.core.exception.OStorageException: Error on executing command: OSQLQuery [text=select count(*) from activity where type = 2 and stamp > 1341840500 and stamp < 1342445448 and communities contains #7:0] Error: java.lang.IllegalMonitorStateException
 * ?? why?
 * => **create index compositeIndex on activity (type, stamp) notunique
 * => improvement to 4.6 sec(s).

* friends (Contact.type = 0) of given user (#8:0)
 * **select from (traverse b from (select from Contact where a = #8:0 and type = 0)) where @class = 'User'**
 * 2 item(s) found. Query executed in 0.283 sec(s).
 * ?? is there a simpler way to construct the query

* gets all people working in org. units superior to org. unit of given user (#8:1)
 * **select from user where unit in (select from orgunit where descendants in (traverse unit from #8:1))**
 * 809 item(s) found. Query executed in 0.225 sec(s).
 * DEPRECATED:
  * **select unit from user where @rid = #8:1**
  * 1 item(s) found. Query executed in 0.0030 sec(s). ==> unit's rid: #6:8
  * **select from user where unit traverse(0,1) (descendants contains #6:8)**
  * 809 item(s) found. Query executed in 0.458 sec(s).

* mostly visited/readed articles (Activity.type = 4) in a given community (#7:0)
 * ?? how to construct such query without 'GROUP BY'?