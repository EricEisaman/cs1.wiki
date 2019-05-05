[ NOT YET IMPLEMENTED ]

Moving soon to **lowdb**.

# Client Side
 
## 💾 Data Storage

```js
CS1.socket.emit('db-store',{avatar : 'Mary'});

CS1.socket.on('db-fail',response=>{
  console.log(response); //{avatar : 'Mary'};
});

CS1.socket.on('db-success',response=>{
  console.log(response); //{avatar : 'Mary'};
});
```

## 💾 Data Retrieval

```js
CS1.socket.emit('db-get','avatar');

CS1.socket.on('db-data',response=>{
  console.log(response); //{avatar : 'Mary'};
});
```


⚠️ Note: **db-fail** is only sent if **db-store** fails, while  **db-get** fails silently.


# Server Side
 
## 💾 Data Storage

```js
let allowedKeys = ['avatar','lastScore'];
socket.on('db-store',data=>{
//check against allowed keys
if(!allowedKeys.includes(Object.keys(data)[0]){
  socket.emit('db-fail',data);
  socket.emit('log','You attempted to store data to an unauthorized key!);
  console.log('Client attempted to store data to an unauthorized key!');
}
//check against max data length
if(JSON.stringify(data).length > maxstore){
  socket.emit('db-fail',data);
  socket.emit('log','You attempted to store too much data and have been denied!);
  console.log('Client attempted to store too much data and was denied!');
}
  
socket.on('db-success',data);
});
```

## 💾 Data Retrieval

```js
socket.on('db-get', key => {

  socket.emit('db-data', data});
});


```

