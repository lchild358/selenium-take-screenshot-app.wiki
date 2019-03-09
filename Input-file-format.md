# Input file format

```javascript
{
  "urls": [
    {
      "url": "https://www.google.com",
      "file": "google",
      "pre": {
        "url": "https://www.google.com",
        "actions": [
          {
            "command":"input",
            "target": {
              "id": "some id",
              "type": "id"
            },
            "value": "some value"
          },
          ...
        ]
      }
    },
    ...
  ]
}
```