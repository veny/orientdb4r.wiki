[[Home]]

[[Technical Feasibility]]

## Questions

1. ?? I assume queries like "_get me friends of given user_" or "_get me co-workers of author of given article_". how should be designed the **Contact** association class in document model? Is the solution presented in model below the right one?
1. ?? What about the attribute **Activity#object** ? Could work following solution?
 * the attribute is only virtual and not defined in the class
 * the attribut will be created ad-hoc with a name representing also the target as follows:
  * INSERT INTO Activity(type,article) VALUES('LikeIt_Article', #12:785)
  * INSERT INTO Activity(type,unit) VALUES('Updated_OrgUnit', #11:23)

![Design v1](https://github.com/veny/orientdb4r/blob/master/fstudy/design_v1.png?raw=true)