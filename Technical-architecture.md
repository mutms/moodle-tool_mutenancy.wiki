## Technical Design Details

Tenants are added as a new context level between system and user contexts. This setup enables permissions to be delegated using standard roles and capabilities. Separate top-level categories are used to ensure tenant content is kept isolated.

### User Accounts
- Accounts can either be global (available across all tenants) or tied to a specific tenant.

### Tenant Categories
- Each tenant is assigned its own top-level category to organize its courses.

### Tenant Managers
- Tenant managers have the authority to manage user accounts and courses within their tenant.
- They are automatically assigned a special role in tenant contexts and their top-level categories.

### Tenant Separation
- Permission restrictions ensure that members of one tenant can’t access courses or categories belonging to another tenant.

### Tenant Cohorts
- Each tenant gets a system-wide cohort for its members when the tenant is created.

### Tenant Associated Users Cohort
- During enrolment or role assignment, user options are limited to those connected to the relevant tenant.
- Associated users are visible in tenant courses but do not receive extra capabilities in tenant contexts.
