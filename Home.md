**DOMAIN OBJECT SECURITY USING SPRING:**
Spring Security provides module named ACL for domain object security. ACL is termed as **Access Control List**. ACL contains identity of domain object, multiple access control entities(ACE) which contains permissions and security identity. Spring security provides built in support for storing ACL data in a relational database and accessing it with JDBC. Each domain object has its own ACL. With an ACL associated with each domain object, we can use object's ACL to make access control decissions on method that involves the object.

We will illustrate with an example where domain object is considered to be a Message class which contains title, body and message Id. Message can be an email message or a general new bulletin which can be posted, deleted. When user posts a message, a new ACL is created using the message ID as the ACL's object identity. When user deletes a message, corresponding ACL is deleted. When a new message is posted, the following three ACE's are inserted into ACL.

The Message Author is permitted to adminstrate the message
A user who has the ROLE_ADMIN role is permitted to delete the message
A user who has ROLE_USER role is permitted to read the message
Spring Security comes with AclEntryVoter class which allows to define for a decision voter for decisions based on ACL's.

