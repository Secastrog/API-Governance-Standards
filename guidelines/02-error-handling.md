# Error Handling Standards (RFC 7807)

All APIs must return errors following the **RFC 7807 Problem Details for HTTP APIs** specification. This ensures all consumers parse errors uniformly.

## Standard JSON Error Format

```json
{
  "type": "https://api.company.com/errors/insufficient-funds",
  "title": "Insufficient Funds",
  "status": 422,
  "detail": "The account balance is lower than the transaction amount.",
  "instance": "/payments/txn-12345",
  "extensions": {
    "currentBalance": 50.00,
    "requiredAmount": 100.00
  }
}
```

## HTTP Status Code Mapping
- `400 Bad Request`: Invalid payload or format.
- `401 Unauthorized`: Missing or invalid JWT.
- `403 Forbidden`: Valid JWT, but lacks required permissions (scopes).
- `404 Not Found`: Resource does not exist.
- `422 Unprocessable Entity`: Business logic validation failed (e.g., insufficient funds).
- `500 Internal Server Error`: Unhandled exceptions. Must never leak stack traces.
