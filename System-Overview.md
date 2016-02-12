**Usage**

At first, you will go to the login screen, in this screen, you can either log in as *Maintainer* or *User*. *Maintainer* works to check the inventory and fill it as needed, while *User* is the one who request for the letter.

![Login Screen](https://raw.githubusercontent.com/CSCWLab2015/webserver/master/backend/res/login.png)

To log in, please refer to the [Credential page](https://github.com/CSCWLab2015/webserver/wiki/Front-end-authentication-credentials)

If you log in as *User*, you can request a letter from the text field, and eventually the server will respond with the status, and it will inform you from the status, if there's an error or the job is done.

![User page](https://raw.githubusercontent.com/CSCWLab2015/webserver/master/backend/res/printing.png)

If you login as *Maintainer* you can add bricks and plates. This is to ensure that the inventory is available, when the user requested a letter.

![Maintainer page](https://raw.githubusercontent.com/CSCWLab2015/webserver/master/backend/res/maintainer.png)


**Description**

Functionality:
* Request one letter at a time
* Inventory management
* Status update
* Logged activity of the backend to file for further maintainance

Limitation and Future Work:
* Only one letter can be requested
* FATAL Error can't be differentiated
* Unable to sync with the real inventory if there's a defect