
## gadha

`lightweight nodejs server`


## Get started

### Installation

Inside terminal
```js
npm install gadha
```

### Usage

```js
import server from 'gadha'

const PORT = process.env.PORT || 8080

const app = server()

app.get('/endpoint', (req, res) => {
    res.end('hellow world!')
})

app.listen(
    PORT,
    () => console.log(`listenting on ${PORT}`)
)
```

Visit [http://localhost:8080](http://localhost:8080) in your browser

___

you can do 
```js
app.post(...)

app.put(...)

app.delete(...)
```
for corresponding `http methods`

## Explaination
`server` returns [http server](https://nodejs.org/docs/latest-v26.x/api/http.html#class-httpserver)