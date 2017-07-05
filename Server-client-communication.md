**GET /word**
```json
response: {
    "progress": {
        "current": 5,
        "max": 10
    },
    "word": {
        "id": 6261,
        "word": "banana"
    },
    "pictures":[
    {
        "url": "/media/6216.png",
        "id": 4
    },
    {
        "url": "/media/6414.png",
         "id": 16
    },
    {
        "url": "/media/1615.png",
        "id": 75
    },
    {
        "url": "/media/6215.png",
        "id": 215
    }]
}
```

**POST /check_answer/**

```json
body: { 
    "word_id" : 14,
    "pic_id" : 6261 
}
```

```json
response: {
    "word": "banana",
    "correct": true
}
```