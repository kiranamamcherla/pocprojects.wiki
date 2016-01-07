**DOMAIN OBJECT SECURITY USING SPRING:**
Spring Security provides module named ACL for domain object security. ACL is termed as **Access Control List**. ACL contains identity of domain object, multiple access control entities(ACE) which contains permissions and security identity. 

An ACE's permissions are represented by a particular bit mask with each bit value for a particular type of permission. 
The **BasePermission** class predefined five basic permissions: **READ** (bit 0 or integer 1), **WRITE** (bit 1 or integer 2), **CREATE** (bit 2 or integer 4), **DELETE** (bit 3 or integer 8) and **ADMINISTRATION** (bit 4 or integer 16).

Each ACE contains permissions for a particular SID. An SID can be a principal (PrincipalSid) or an authority (GrantedAuthoritySid) to associate with permissions.

Spring security provides built in support for storing ACL data in a relational database and accessing it with JDBC. Each domain object has its own ACL. With an ACL associated with each domain object, we can use object's ACL to make access control decissions on method that involves the object.

We will illustrate with an example where domain object is considered to be a News Article  which contains title, description of article and article Id. 

The code associated with this repository contains the working example of how the News Article domain object is secured for Admin access and User access.

Spring Security provides built-in support for storing ACL data in RDBMS and accessing with JDBC. In this example, we have used MySQL database for storing ACL data. The db scripts are present in sql.txt file. Spring Security also supports caching ACL objects. ACL Configurations are stored in newsbulletin-acl.xml. 

When user posts a news article, a new ACL is created using the article id as the ACL's object identity. When user deletes a news article, corresponding ACL is deleted. When a news article is posted, the following three ACE's are inserted into ACL.

* The News Article Author is permitted to administrate the news article.
* A user who has the ROLE_ADMIN role is permitted to delete the news article.
* A user who has ROLE_USER role is permitted to read the news article.

Spring Security comes with AclEntryVoter class which allows to define a decision voter that votes for decisions based on ACLs. As per the ACL configuration defined in the code, ACL voter votes for an access control decision if a method has the ACL_MESSAGE_DELETE access attribute and if the current user has ADMINISTRATION or DELETE permissions in the domain object ACL, the user will be permitted to delete the message. 
The voter configured has to be included in access decision manager to vote for decisions.
