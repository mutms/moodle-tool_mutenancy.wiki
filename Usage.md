## Multi-tenancy usage

### Creation of tenant member accounts

Tenant members are users associated with one specific tenant. They cannot access courses of any other tenants. By default, tenant members can access standard non-tenant courses. Their access can be restricted with regular category permissions.

Tenant member accounts can be managed by tenant managers.

Use cases for tenant members:

* Delegation of user account creation and management to tenant managers.
* Full separation of accounts in different tenants (best done with no global courses outside of tenants).

To create new tenant member accounts:

1. Log in as site admin, switch to tenant, and press "Add a new user" on the "Browse list of user" administration page.
2. Log in as tenant manager, switch to tenant, use the Tenant management menu to open tenant management, go to the Users tab, and press "Create account".
3. Log in as site admin, and use Upload users with a file containing an additional "tenant" column.

To migrate an existing global account to a tenant member account:

1. Log in as site admin, navigate to a user profile, and use the "Allocate user" dialog to migrate the user to a tenant member account.
2. Log in as site admin, navigate to the "Browse list of user" administration page, and use the bulk action to allocate users to tenants.

The process of deallocating tenant members from tenants is analogous to tenant member allocation.

### Associating global users with tenants

Global users can be associated with a tenant via a regular cohort selected in the tenant configuration. By default, non-associated global users are not visible in tenant courses as candidates for enrolments, tenant program allocations, and other similar areas.

Tenant managers do not have any special permissions to manage associated users or their accounts.

Use cases for associating users with tenants:

* Delegating top-level tenant category to projects to be used by a cohort of global users.

To associate global users with a tenant (note that the associated users cohort must already be selected in the tenant configuration):

1. Log in as site admin, navigate to the Users tab in tenant management, and press "Allocate users".
2. Log in as site admin, navigate to the "Browse list of user" administration page, and use the bulk action to add users to the Associated users cohort.
3. Use the standard cohort UI to manually add users to the Associated users cohort.
