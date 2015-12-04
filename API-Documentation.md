**Show Resources**
----
  Returns json data about the number of plates and bricks.

* **URL**

  /resources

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
		id: 1,
		name: "brick",
		amount: 28
	},
	{
		id: 2,
		name: "plate",
		amount: 475
	}
]
   ```
 
* **Error Response:**

  * **Code:** 500 Internal Server Error <br />
    **Content:** `{ error : "Something occurred in the server" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`