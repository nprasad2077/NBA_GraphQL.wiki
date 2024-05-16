### How can I use JavaScript to query this endpoint?

To query the NBA GraphQL API using JavaScript, you can use the `fetch` API or a library like `axios`. Below are examples of both methods:

### Using the `fetch` API

```javascript
const query = `
query {
  playerTotalsAll(name: "LeBron James") {
    playerName
    position
    season
    team
    games
    id
  }
}`;

const url = 'https://nbaapi.com/graphql/';

fetch(url, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    query: query,
  }),
})
  .then(response => response.json())
  .then(data => {
    console.log(data);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

### Using `axios`

First, install `axios` if you haven't already:

```bash
npm install axios
```

Then, you can use the following code:

```javascript
const axios = require('axios');

const query = `
query {
  playerTotalsAll(name: "LeBron James") {
    playerName
    position
    season
    team
    games
    id
  }
}`;

const url = 'https://nbaapi.com/graphql/';

axios.post(url, {
  query: query,
})
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

### Explanation:

1. **Define the GraphQL Query**:
   - The `query` variable holds the GraphQL query string.

2. **Set the API Endpoint**:
   - The `url` variable holds the API endpoint URL.

3. **Making the Request**:
   - Using `fetch`: 
     - Set the `method` to `'POST'`.
     - Set the `headers` to include `'Content-Type': 'application/json'`.
     - Convert the query into a JSON string and include it in the `body`.
   - Using `axios`: 
     - Use `axios.post` with the URL and query object.

4. **Handling the Response**:
   - Parse the JSON response and handle it in the `.then` block.
   - Catch and handle any errors in the `.catch` block.

By following these steps, you can query the NBA GraphQL API and handle the response using JavaScript.