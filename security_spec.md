# Security Specification for WhatsApp Global Manager

## 1. Data Invariants
- **Customers**: Shared profile for a WhatsApp contact. ID is the phone number. Must have `updatedAt` and `updatedBy`.
- **Accounts**: WhatsApp account configurations. Owner-specific.

## 2. The "Dirty Dozen" Payloads (Deny Cases)
1. Creating customer without auth.
2. Updating customer `updatedBy` to another user's UID.
3. Updating customer with an extremely large `remarks` (DDoS).
4. Updating customer with an invalid phone ID format.
5. Reading an account document that doesn't belong to the user.
6. Creating an account with `ownerId` different from `request.auth.uid`.
7. Updating an account's `ownerId` after creation.
8. Deleting a customer profile (only soft deletes or admin).
9. Injecting non-string values into tags.
10. Spoofing `updatedAt` with a client timestamp.
11. Bypassing size limits on the name field.
12. Listing all accounts across all users.

## 3. Test Runner Concept
The tests will verify that `PERMISSION_DENIED` is returned for the above.
