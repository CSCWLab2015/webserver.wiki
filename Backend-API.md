**Show Resources**
----
  Returns json data about the number of plates and bricks.

* **URL**

  `/resources`

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
   ```json
[
	{
		"id": 1,
		"name": "brick",
		"amount": 28
	},
	{
		"id": 2,
		"name": "plate",
		"amount": 475
	}
]
   ```
 
* **Error Response:**

  * **Code:** 500 Internal Server Error <br />
    **Content:** `{ error : "Something occurred in the server" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`


**Submit Resources**
----
  Submit the resources based on the Body parameter and return the status of submission.

* **URL**

  `/resources`

* **Method:**

  `POST`
  
*  **URL Params**

  None

* **Data Params**
Content type: json
  * *type* : The type of the resources, can be "brick" or "plate"
  * *amount* : Amount of the resources to be added

  **Example:** 
   ```json
	{
		"type": "brick",
		"amount": 5
	}
   ```

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
   ```json
{
    "message": "Adding 5 plate(s) success"
}
   ```
 
* **Error Response:**

  * **Code:** 500 Internal Server Error <br />
    **Content:** `{ error : "Something occurred in the server" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`
  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "The letter requested does not exist" }`

  OR

  * **Code:** 400 Bad Request <br />
    **Content:** `{ error : "Malformed body parameter" }`


**Request for letter**
----
  Returns json data about the data of a letter, and calculate the resources needed. Note: It will reduce the number of the resources.

* **URL**

  `/letter/:id`

* **Method:**

  `GET`
  
*  **URL Params**

    **Required:**
 
   `id=[char between a to z]`


* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
   ```json
{
	"id": 1,
	"letter": "a",
	"urlImage": "pictures/a.png",
	"cost": 12
}
   ```
 
* **Error Response:**

  * **Code:** 500 Internal Server Error <br />
    **Content:** `{ error : "Something occurred in the server" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`
  OR

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "The letter requested does not exist" }`

  OR

  * **Code:** 400 Bad Request <br />
    **Content:** `{ error : "The resources is not enough." }`