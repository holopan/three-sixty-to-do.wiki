## URL
  - Developmemt : `localhost:1112`
  - Production : `-`

## Path
  - `/remove`

## Method
  - POST

## Headers
  - Content-Type: `application/x-www-form-urlencoded`

## Parameters
| Key | Require | Type | Value | 
| -------- | -------- | -------- | -------- |
| id | ✔️  | `int` | 1 | 
 

## Response 
```json
{
    "status": true,
    "message": "success",
    "data": {
        "id": 1,
        "title": "test",
        "detail": "test_detail",
        "status": "pending"
    }
}
```