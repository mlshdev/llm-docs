> Pinned source for Vast.ai main: [sdk/python/reference/transfer-credit.mdx](https://github.com/vast-ai/docs/blob/27daefd93eb934382d022e85810a0e0d95c49531/sdk/python/reference/transfer-credit.mdx)
> Canonical documentation: https://docs.vast.ai/sdk/python/reference/transfer-credit

# VastAI.transfer_credit

Transfer credit to another account, or move it back from one of your sub-accounts (`sender`, its ID).

## Signature

```python
VastAI.transfer_credit(
    recipient: str,
    amount: float,
    sender: str = 'me',
    idempotency_key: str | None = None
) -> dict
```

## Parameters

**Property (type: str; required)**

email (or id) of recipient account

**Property (type: float; required)**

dollars of credit to transfer

**Property (type: str)**

id of one of your sub-accounts to move credit back from (see show subaccounts); the recipient must then be you (me)

**Property (type: str | None)**

key that makes a retried transfer move credit only once (1-128 of A-Z a-z 0-9 . \_ : -)

## Returns

`dict`

## Example

```python
from vastai import VastAI

client = VastAI(api_key="YOUR_API_KEY")
result = client.transfer_credit(recipient="value", amount=1.0)
print(result)
```
