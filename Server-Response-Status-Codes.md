Every response and callback form the Okay service contains _status_:
```js
"status": {
    "code": <status code>,
    "message": "status message"
}
```

Here is the list of all possible codes:

|Code|Value|
|----|-----|
|-1  |INCOMPLETE|
|0   |SUCCESS|
|101 |ERROR|
