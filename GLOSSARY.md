# Pala

Pala's shared product language distinguishes internal tenant and workspace
membership from external billing parties and commercial records.

## Language

**Organization**:
An isolated tenant that owns users, workspaces, projects, clients and billing
records.

**Client**:
An external person or organization that may be the billing party for a project.
_Avoid_: Customer, account

**Product**:
A reusable, organization-managed saleable product that can be assigned to a
project.

**ServicePlan**:
A reusable organization-managed offering priced for a one-time fee, retainer
or subscription.

**ProjectPricingComponent**:
A project-specific charge represented by a quantity, unit price, currency and
commercial type. It may contain a snapshot of a Product or ServicePlan.

**Invoice**:
A request for payment created manually for a project or organization client.

**InvoiceLineItem**:
A single manually entered or project-snapshot-based charge on an invoice.
