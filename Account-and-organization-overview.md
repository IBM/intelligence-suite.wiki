Your Intelligence Suite account represents your company and is subdivided into one or more organizations.

Organizations act as data boundaries in Supply Chain Intelligence Suite. Each organization has its own independent configuration, data, and user access settings. Organizations can be used to further divide an account by brand, department, geography, or into build and production environments. By default, Intelligence Suite accounts start with a live production organization and a test sandbox organization. When users are added to an organization, they are also automatically added as members of the account to which that organization belongs.

All users with access to Supply Chain Intelligence Suite are able to view users in the user management interface available from the link in the Management section of the side menu of Supply Chain Intelligence Suite. Organization administrators can also manage users.

### Managing Users

![image](https://user-images.githubusercontent.com/101208896/186668540-68f6e55c-2cc9-485f-b3ec-9eeae075a598.png)


Organization administrators can invite colleagues inside or outside of their organization to Supply Chain Intelligence Suite. The permissions of each user depend on their access groups. Users can be part of one or more of the following access groups:

**Account administrators**

Users in this access group can manage organizations, applications, add-ons, tools, and connectors in the account. They also can remove users from the account, which also removes the user from all organizations.  This access group is assigned to a main contact from your company when your account is created and cannot be assigned in the User management feature.

**Note**: Inside of an organization, the permissions of Account administrators are based on the other user access groups that they are assigned within it (Organization administrator, Builder user, and General user). Account administrators must also have an Organization administrator role to add and modify users in their organization.

**Organization administrator**

Users in this access group can add, invite, edit, and delete users in their organization. They can also add other organization administrators to their organizations.  They cannot remove users from the account.  Only an Account administrator can do so.  

**Builder user**

Users in this access group can view, create, and manage resources for their organization by using the Builders.

Resources are accessible artifacts created by a user or service, including but not limited to rules, cards, dashboards, and work queues.

**Important**: Users must be assigned to both Organization administrator and Builder access groups to access the Builders in the side menu.

**General user**

Users in this access group can view users in their account and use the applications to which they are entitled. All users are assigned this access group by default.

**Onboarding team (Transparent Supply only)**

Users in this access group can register products and facilities, upload Transparent Supply data for their organization, select or change their organization's data access control policy, and view and manage documents.

**Note:** This role is only available for organizations that have access to Transparent Supply.

## Related Topics
   - [Getting access to the APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/Getting%20Started/)
#### Parent topic:
  -  [Solution Guide](https://github.com/IBM/intelligence-suite/wiki)