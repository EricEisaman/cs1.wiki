[ NOT YET IMPLEMENTED ]

Moving soon to **lowdb**.

# Client Side
 
## 💾 Data Storage

```js
socket.emit('db-store',{key:'avatar', value: 'Mary'});

socket.on('db-fail',response=>{
  console.log(response); //{key:'avatar', value: 'Mary'};
});

socket.on('db-success',response=>{
  console.log(response); //{key:'avatar', value: 'Mary'};
});
```

## 💾 Data Retrieval

```js
socket.emit('db-get','avatar');

socket.on('db-data',response=>{
  console.log(response); //{key:'avatar', value: 'Mary'};
});
```


⚠️ Note: **db-fail** is only sent if **db-store** fails, while  **db-get** fails silently.

