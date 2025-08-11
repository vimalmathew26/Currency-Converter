# Instructions to run the application locally
 ## Git Cloning
   ```sh
   git clone https://github.com/CoderVimalMathew/Hatio_SOE.git
       
   cd Hatio_SOE
```
 ## Run spring boot application
 ```sh
   Command: mvn spring-boot:run
```
## REST Endpoints

### In terminal

* GET Command:
  `curl localhost:8080/api/rates?AFN`

  * Displays rates for the base currency AFN.
  * If no base currency is given, USD will be used by default.
* POST Command:

  ```bash
  curl -X POST http://localhost:8080/api/convert \
       -H "Content-Type: application/json" \
       -d '{"from": "USD", "to": "EUR", "amount": 100}'
  ```

  * Output: `{"from":"USD","to":"EUR","amount":100.0,"convertedAmount":96.55}`

### In Postman

* Install the Postman desktop agent to run local ports: [https://www.postman.com/downloads/](https://www.postman.com/downloads/)
* Create a new request:

  * GET: `localhost:8080/api/rates?RWF`
  * POST: `localhost:8080/api/convert` (Add the raw data as JSON in the body to get results).

