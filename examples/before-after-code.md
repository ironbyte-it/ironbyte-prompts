# Before & After Code Examples

This guide illustrates the difference between naive AI-generated code and disciplined, security-first code produced using IronByte prompts.

---

## Example 1: Parameterized Queries & Authorization Checks

**Scenario**: An endpoint fetches an invoice by ID for an authenticated user.

### Before (Naive AI Output)

```python
@app.get("/invoices/{invoice_id}")
def get_invoice(invoice_id: str, db=Depends(get_db)):
    # Vulnerable to SQL injection and missing ownership/authorization check (IDOR)
    query = f"SELECT * FROM invoices WHERE id = '{invoice_id}'"
    row = db.execute(query).fetchone()
    return dict(row)
```

**Issues**:
- String interpolation allows SQL injection.
- Any authenticated (or unauthenticated!) user can read any invoice ID (Broken Object Level Authorization / IDOR).
- `SELECT *` exposes internal columns; missing `404` handling crashes with `TypeError` when `row` is `None`.

### After (Using [security-master-rules.md](../prompts/03-security/security-master-rules.md) & [api-security.md](../prompts/03-security/api-security.md))

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy import text

router = APIRouter()

@router.get("/invoices/{invoice_id}", response_model=InvoiceSummaryDTO)
def get_invoice(
    invoice_id: int,
    current_user: User = Depends(get_current_user),
    db=Depends(get_db),
):
    row = db.execute(
        text(
            "SELECT id, amount_cents, currency, status, issued_at "
            "FROM invoices WHERE id = :invoice_id AND owner_id = :owner_id"
        ),
        {"invoice_id": invoice_id, "owner_id": current_user.id},
    ).mappings().first()

    if row is None:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Invoice not found")

    return InvoiceSummaryDTO(**row)
```

**Improvements**:
- Parameterized SQL query prevents injection.
- Enforces `owner_id = :owner_id` on the server to prevent IDOR.
- Uses explicit column selection and a response DTO.

---

## Example 2: Secrets Management & Constants Distinction

### Before (Naive AI Output)

```javascript
const JWT_SECRET = "super-secret-dev-key-123";
const MAX_LOGIN_ATTEMPTS = 5;
```

### After (Using [secrets-management.md](../prompts/03-security/secrets-management.md))

```javascript
// Secret loaded from environment / secrets manager and validated at startup
const JWT_SECRET = process.env.JWT_SECRET;
if (!JWT_SECRET || JWT_SECRET.length < 32) {
  throw new Error("Missing or weak JWT_SECRET configuration");
}

// Legitimate application constant — does NOT need to be moved to a secret manager
const MAX_LOGIN_ATTEMPTS = 5;
```

**Key lesson**: Secrets must never be hardcoded and should come from a secure configuration source (and a secrets manager in production). Legitimate, non-secret domain constants like `MAX_LOGIN_ATTEMPTS` remain normal code constants.

---

## Example 3: Avoiding N+1 Database Queries

### Before

```python
orders = db.query(Order).limit(50).all()
result = [
    {"id": o.id, "customer_email": o.customer.email}  # Triggers 1 query per order
    for o in orders
]
```

### After (Using [query-optimization.md](../prompts/04-database/query-optimization.md))

```python
from sqlalchemy.orm import joinedload

orders = (
    db.query(Order)
    .options(joinedload(Order.customer))
    .order_by(Order.created_at.desc())
    .limit(50)
    .all()
)
result = [{"id": o.id, "customer_email": o.customer.email} for o in orders]
```
