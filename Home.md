Welcome to the aws-servicecontrolpolicies wiki!

Service Control Policies are un affected for management account
SCP are Account Permission Boundaries which means they limit what aws account can do, Including account root user can do with that account. 
A/C root user has full permission on that aws account, with SCP you are restricting what the account itself can do specifically any identity with in that account so that you are indirectly restricting the account root user by reducing the allowed permissions on the account and also 
reducing the effective permission on the account root user.

We can apply SCP for the usage of the a/c example using outside specific region
We can apply SCP to allow certain size ec2 instance to be used with in the account
SCP wont grant any permissions and they are just the boundaries. They define the limit of what is and what is not allowed with in the account
The identities to be give permisstion; SCP can limit permission 
SCP can be block by default and allow certain servicess which is an allow list
or 
Allow by default and block certain servicess which is a deny list and default is deny list. 

For default implementation SCP has no effect. 
SCP dont grant permission when SCP is enabled there is an implicit default deny just like IAM policies
SCP is a deny list architecture - User need to add any restriction example Deny S3 --Deny S3 API Access
Priority Rule is Deny --> Allow ---> Deny
Anything explicitly allowed in an SCP is a service which can have access granted to identities with in that account unless there is an explicit deny. Explicit deny always wins. 
To add allow list it is two part architecture 1) Remove AWS full access policy whihc means only default implicit default deny in place and active and add any service in a new policy

 
