## Technical architecture details

Tenants are added as a new context level between system and user contexts. This setup enables permissions to be delegated using standard roles and capabilities. Separate top-level categories ensure that tenant content remains isolated.

### Tenant categories

- Each tenant is assigned its own top-level category to organize its courses.

### Tenant users

User accounts can be either global (available across all tenants) or tied to one specific tenant, known as tenant members.

Tenant users are the set of tenant members and the subset of global users associated with the tenant.

- *Global users* – normal user accounts that can be managed by global admins.
- *Tenant members* – users belonging to a particular tenant, managed by tenant managers.
- *Users associated with a tenant* – global users who participate in one or more tenants. Associated users are visible in tenant courses but do not receive additional capabilities in tenant contexts.

### Tenant managers

- Tenant managers have the authority to manage tenant member accounts and courses within their tenant.
- They are automatically assigned a special role in tenant contexts and in their top-level categories.
- Global users may be assigned as tenant managers for multiple tenants. The current tenant can be selected in the *Switch tenant* navigation widget.

### Tenant separation

- Permission restrictions ensure that members of one tenant can’t access courses or categories belonging to another tenant.

### Tenant cohorts

- Each tenant gets a system-wide cohort for its members when the tenant is created.
- Tenant cohorts are automatically synced to include all tenant members and associated users.

### Associated users cohort

- An optional regular cohort that is selected during tenant creation and updates.
- During enrolment or role assignment, user options are limited to those connected to the relevant tenant.
- Associated users are visible in tenant courses but do not receive extra capabilities in tenant contexts.
- Multiple tenants may share the same cohort of associated users.
