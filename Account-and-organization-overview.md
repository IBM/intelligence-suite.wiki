Your Intelligence Suite account represents your company and is subdivided into one or more organizations.

Organizations act as data boundaries in Supply Chain Intelligence Suite. Each organization has its own independent configuration, data, and user access settings. Organizations can be used to further divide an account by brand, department, geography, or into build and production environments. By default, Intelligence Suite accounts start with a live production organization and a test sandbox organization. When users are added to an organization, they are also automatically added as members of the account to which that organization belongs.

All users with access to Supply Chain Intelligence Suite are able to view users in the user management interface available from the link in the Management section of the side menu of Supply Chain Intelligence Suite. Organization administrators can also manage users.

### Managing Users

![image](https://user-images.githubusercontent.com/101208896/190718324-6aad6524-78bd-46c5-aa87-12edffc4fb1d.png)


Organization administrators can invite colleagues inside or outside of their organization to Supply Chain Intelligence Suite. The permissions of each user depend on their access groups. Users can be part of one or more of the following access groups:

**Account administrators**

Users in this access group can manage organizations, applications, add-ons, tools, and connectors in the account. This access group is assigned to a main contact from your company when your account is created and cannot be assigned in the User management feature.

**Note**: Inside of an organization, the permissions of Account administrators are based on the other user access groups that they are assigned within it (Organization administrator, Builder user, and General user). Account administrators must also have an Organization administrator role to add and modify users in their organization.

**Organization administrator**

Users in this access group can add, invite, edit, and delete users in their organization. They can also add other organization administrators.

**Builder user**

Users in this access group can view, create, and manage resources for their organization by using the Builders.

Resources are accessible artifacts created by a user or service, including but not limited to rules, cards, dashboards, and work queues.

**Important**: Users must be assigned to both Organization administrator and Builder access groups to access the Builders in the side menu.

**General user**

Users in this access group can view users in their account and use the applications to which they are entitled. All users are assigned this access group by default.

**Onboarding team (Transparent Supply only)**

Users in this access group can register products and facilities, upload Transparent Supply data for their organization, select or change their organization's data access control policy, and view and manage documents.

**Note:** This role is only available for organizations that have access to Transparent Supply.

### Performing Tasks in the User Management Interface

Select the "User management" link in the left side menu of Supply Chain Intelligence Suite to see an overview of the users in your organization and their assigned access groups.

![image](https://user-images.githubusercontent.com/101208896/190718363-2da863b1-8bb6-4eb5-88f1-4dfbe8048797.png)


**Add a user**

You can add a new user to your organization with the "Add user" button on the User management page.

Provide the new user's first name, last name, email address and to which access groups they should be added on the "Add user" page, then use the "Add" button to invite the user to your organization. You must be an organization administrator to add a user.

![image](https://user-images.githubusercontent.com/101208896/190718418-39ccf7e5-6a25-4acf-b325-181d618bdf40.png)


**Search for a user**

Search for users within your organization using the "Search for users" search box on the User management page. You can search for a name or an email address.

![image](https://user-images.githubusercontent.com/101208896/190718465-8d1eb9da-bea1-4757-a0c3-b075e9249721.png)


**Filter users by access group**

To filter your the users in your organization by access group, click on the filter button beside the search box on the User management page. Choose access groups to be included in the filter, then use the the "Apply" button to show only those users that match your filter. You can remove all applied filters with the "Clear filters" button.

![image](https://user-images.githubusercontent.com/101208896/190718567-5c196556-5e56-4d38-b418-401dc1d3f238.png)

![image](https://user-images.githubusercontent.com/101208896/190718591-1978e151-32f6-4603-ad07-4e070c65eafe.png)



**Modify a user**

Click on the three vertical dots on any entry in the user list to access a context menu with options to modify the user. Only organization and account administrators can modify a user.

![image](https://user-images.githubusercontent.com/101208896/190718628-001b9cce-be93-4d65-935b-3d7529b16b7a.png)


**Edit user's access groups**

This option allows you to change to which access groups a user belongs. Choose the access groups for the user and use the "Save" button to apply your changes. You must be an organization administrator to edit a user's access groups.

![image](https://user-images.githubusercontent.com/101208896/190718652-edc9f9ce-6be4-435b-be9f-116bf23ab6cb.png)


**Remove user from org**

This option removes the selected user from your organization, but the user will remain in your account and may be a member of other organizations. You must be an organization administrator to remove a user from your organization.

![image](https://user-images.githubusercontent.com/101208896/190718686-cc544f21-683d-4ad9-8c3e-f8504117b984.png)


**Delete user from account**

This option removes the selected user from your account and all organizations. You must be an account administrator to remove a user from your account.

## Related Topics
   - [Getting access to the APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/Getting%20Started/)
#### Parent topic:
  -  [Solution Guide](https://github.com/IBM/intelligence-suite/wiki)