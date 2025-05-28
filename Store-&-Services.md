# Store Layer (Pinia)
## Coin Store
[store/coinStore.js](https://github.com/BojkovaA/CryptoTracker/blob/master/src/store/coinsStore.js)  
Defines a Pinia store that manages the state related to cryptocurrency coin data. It provides a reactive state variable (coinDataTop50) and an asynchronous action (fetchCoins) that retrieves and stores the top 50 coins by market capitalization using the CoinCap API.

Implementation Details:

* Uses the defineStore function from pinia with the setup syntax (composition API).

* Declares a ref variable coinDataTop50 to hold the list of top 50 coins.

* The fetchCoins function calls CoinService.getCoins(), slices the first 50 entries from the API response, and stores them in coinDataTop50.

* Basic error handling is included using a try...catch block.  

# Service Layer  
## Coin Service
[service/CoinService.js](https://github.com/BojkovaA/CryptoTracker/blob/master/src/service/CoinService.js)  
Purpose:
Provides a method to fetch coin data from the CoinCap API. This service encapsulates HTTP requests using Axios and abstracts the API interaction for coins.

Functionality:

* getCoins() fetches all available coins from the CoinCap API.

* Uses a custom API key for authenticated requests.

```js
import axios from "axios"
import API_KEY from "./key"

class CoinService {
  static getCoins() {
    return axios.get(`https://rest.coincap.io/v3/assets?apiKey=${API_KEY}`)
  }
}

export default CoinService
```

## Chart Service
[service/ChartService.js](https://github.com/BojkovaA/CryptoTracker/blob/master/src/service/ChartService.js)  
Purpose:
Provides a function to fetch historical chart data for a selected cryptocurrency over different time ranges. It converts the selected time period into a specific interval and time range, then makes a request to the CoinCap historical data endpoint.  

Key Features:

* Dynamically calculates the interval, startDate, and endDate based on the period argument (1DAY, 7DAY, or 1MTH).

* Makes a GET request to CoinCap's /history endpoint with start, end, and interval as query parameters.

* Uses an authorization header with API key.

```js
return axios.get(`https://rest.coincap.io/v3/assets/${coin}/history`, {
      params: {
        interval,
        start: startDate.getTime(),
        end: endDate.getTime()
      },
      headers: {
        Accept: "application/json",
        Authorization: `Bearer ${API_KEY}`
      }
    })
```

## Auth Service
[service/authService.js](https://github.com/BojkovaA/CryptoTracker/blob/master/src/service/authService.js)  
Purpose:
Handles custom login logic using Firestore (not Firebase Auth directly). It allows users to log in using either their email or username, and compares the input password with the stored one in the Firestore users collection.

Implementation Details:

* Queries the users collection by email first.

* If no result is found, it falls back to searching by username.

* Verifies if the password from Firestore matches the input.

* Returns an object indicating success or failure and includes user info on success.


# Firebase
firebase/firebase.js  
Purpose:
Initializes and exports the Firebase app configuration along with Firestore and Authentication services. This is the centralized file for setting up Firebase SDK in the application.

Features:

* Sets up Firebase with the provided config.

* Exports db (Firestore instance) and auth (Authentication instance) for reuse.
```js
import { initializeApp } from 'firebase/app';
import { getFirestore } from 'firebase/firestore';
import { getAuth } from 'firebase/auth';

const firebaseConfig = {
  apiKey: 'your-api-key',
  authDomain: 'your-auth-domain',
  projectId: 'your-project-id',
  storageBucket: 'your-bucket',
  messagingSenderId: 'your-id',
  appId: 'your-app-id'
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const auth = getAuth(app);

export { db, auth };
```