# RESTful API Design Guidelines

## 1. Naming Conventions
- URLs must be **lowercase** and use **kebab-case**.
- Use **nouns** (plural) to represent resources, never verbs.
  - ✅ `GET /users`
  - ❌ `GET /getUsers`
  - ✅ `POST /users/123/activate` (Verbs are only allowed for specific actions at the end of a path).

## 2. HTTP Methods
- `GET`: Retrieve a resource or collection. Must be idempotent and safe.
- `POST`: Create a new resource. Not idempotent.
- `PUT`: Fully replace a resource. Idempotent.
- `PATCH`: Partially update a resource. Idempotent.
- `DELETE`: Remove a resource. Idempotent.

## 3. Versioning
APIs must be versioned in the URL path.
- ✅ `https://api.company.com/v1/payments`
- Do not use minor versions in URLs (no `v1.1`). Minor changes must be backwards compatible.
