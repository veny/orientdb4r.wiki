[[Home]]

This feasibility study represents analysis and evaluation of OrientDB graph-document database engine based on

* an "almost" real application domain model
* a set of use cases typical for a Web2.0 application with social aspects

Expected goals of the study are

* design strategies for domain model conversion into OrientDB classes
* set of typical SQL queries solving data mining with social character
* performance observations and recommendations


# Domain Model
![Domain Model](https://github.com/veny/orientdb4r/blob/master/fstudy/domain_model.png?raw=true)

## Legenda

**User** - a user in system

**OrgUnit** - an organisational unit intended to represent hierarchical/tree structure of an organisation
* descendants - set of subordinated units

**Community** - 