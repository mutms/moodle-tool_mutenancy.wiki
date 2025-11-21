# Multi-tenancy

Multi-tenancy refers to the ability to create isolated entities, known as tenants, within a single instance of an LMS
(Learning Management System). Each tenant operates independently, managing its own users, roles, appearance, courses,
and settings. This feature is particularly beneficial for organizations that require multiple self-contained business
units or client organizations within a single LMS installation.

The standard, free Moodle™ distribution does not support multi-tenancy. This functionality is exclusively available
through Moodle Workplace, provided by Moodle HQ and a limited number of certified partners.

*Multi-Tenancy for Moodle™* is a plugin set (with a core patch) that introduces multi-tenancy functionality to standard
Moodle™ installations. The source code is fully open and free, governed by the terms of the GPL 3.0 license, without
restrictions on commercial use or distribution.

## Multi-tenancy use cases

Multi-tenancy makes it possible to handle a variety of use cases, such as:

1. **Corporate training**  
   Create separate tenants for departments, regions, or subsidiaries. This setup allows for tailored training programs, while management stays centralized.  
   *Example:* A multinational corporation can set up tenants for Europe, Asia, and the Americas, each with its own specific training content while sharing global compliance courses.

2. **Client training**  
   Offer customized learning environments for each client with unique permissions and branding.  
   *Example:* A consultancy firm provides training portals for different clients, ensuring each client sees their unique branding and only their specific training materials.

3. **Partner and vendor training**  
   Provide dedicated tenants for external partners or vendors, giving them secure access to their training materials without interfering with internal operations.  
   *Example:* A manufacturing company trains its distributors and suppliers through separate partner-specific tenants, ensuring they only access relevant information.

4. **Franchise management**  
   Give franchisees their own tenants to run localized training programs while keeping things consistent across the organization.  
   *Example:* A restaurant franchise offers tenants for franchise owners to manage staff training tailored to their region while enforcing corporate standards.

5. **Shared resources**  
   Use shared spaces between tenants to distribute common resources, like compliance courses or company announcements.  
   *Example:* A global healthcare company shares mandatory compliance training across tenants while allowing each region to manage its additional training needs.

## Drawbacks of multi-tenancy

1. **Later splitting of tenants is hard**  
   Breaking up one multi-tenant site into separate independent sites can be a very complex process, requiring site cloning and a lot of data cleanup.

2. **Shared infrastructure issues**  
   If one tenant uses too many resources, it can slow things down for everyone else.

3. **Limited customization**  
   Tenants can make some branding and setting changes, but they're more limited compared to standalone Moodle™ instances.

4. **Security concerns**  
   Even with isolation measures, shared infrastructure creates the risk of vulnerabilities affecting multiple tenants.

5. **Plugin and feature restrictions**  
   Some standard functionalities might not work as expected, and third-party plugins like enrolment or authentication tools may need significant adjustments.

_AI-assisted writing tools were used in the preparation of this documentation._
