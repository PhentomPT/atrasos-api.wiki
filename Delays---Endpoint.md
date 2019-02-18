# Delays

## /delays
### GET
200 Response
```JSON
{
  "results": [
    {
      "_id": "5c69e8a6a0aabb22205ebab5",
      "company": "CP",
      "delay": 60,
      "line": "SINTRA",
      "direction": "LISBON",
      "status": "ACTIVE"
    }
  ]
}
```

500 Response
```JSON
{
  "error": {
    "status": 500,
    "message": "Problem fetching delays"
  }
}
```

### POST
200 Response
```JSON
{
  "status": 200,
  "message": "Delay registered"
}
```

500 Response
```JSON
{
  "error": {
    "status": 500,
    "message": "Problem saving delay"
  }
}
```