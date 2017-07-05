**GET /next_word**
```json
response: {
    "progress": {
        "current": 5,
        "final": 10
    },
    "word": {
        "word_id": 6261,
        "word_string": "banana"
    },
    "pics_array":[
    {
        "url": "/media/6216.png",
        "pic_id": 4
    },
    {
        "url": "/media/6414.png",
          "pic_id": 16
    },
    {
        "url": "/media/1615.png",
        "pic_id": 75
    },
    {
        "url": "/media/6215.png",
        "pic_id": 215
    }]
}
```

**POST /check_answer/<word_id>/**

```json
body: { 
    "pic_id" : 6261 
}
```

```json
response: {
    "progress": {
        "current": 5,
        "final": 10
    },
    "picture": "/media/1561.png",
    "word": "banana",
    "correct": true
}
```