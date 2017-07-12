## Server Routes

If you didn't see the [Setup page](https://github.com/so-technology-watch/html5-indexeddb-nodejs/wiki/1-Setup) I recommend you to do this first before reading the following page.

If you followed the quick setup, your server should now be ready to receive data that you will transmit with [Postman](https://www.getpostman.com/) through the following routes:

___

### Get one entity with the given id:  
`GET http://localhost:3000/api/{entity Category}/{id}`  
- `Example : GET http://localhost:3000/api/car/5`
___

### Get all entities:  
`GET http://localhost:3000/api/{entity Category}`  
- `Example : GET http://localhost:3000/api/car`
___

### Count all entities:  
`GET http://localhost:3000/api/{entity Category}/count`  
- `Example : GET http://localhost:3000/api/driver/count`
___

### Check if an entity exists with the given id:  
`GET http://localhost:3000/api/{entity Category}/exists/{id}`  
- `Example : GET http://localhost:3000/api/car/exists/1`
___

### Edit an entity:  
You need to input a valid JSON object in the body of your request:  

 `PUT http://localhost:3000/api/{entity Category}/{id}`  
- `Example : PUT http://localhost:3000/api/driver/2`  

- `Body: { "id": 38, "firstName": "Hubert", "lastName": "Christophe", "car": 1 }`
___

### Create an entity:  
You need to input a valid JSON object in the body of your request:  

`POST http://localhost:3000/api/{entity Category}/create`  
- `Example : POST http://localhost:3000/api/car/create`

- `Body: { "maker": "Peugeot", "model": "106", "year": 1991, "driver": 2 }`
___

### Delete an entity:  
`DELETE http://localhost:3000/api/{entity Category}/{id}`  
- `Example : DELETE http://localhost:3000/api/car/4`

If you want to use the API without Postman, go to [the Front section](https://github.com/so-technology-watch/html5-indexeddb-nodejs/wiki/3-Use-the-front) !