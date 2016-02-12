Welcome to the web server wiki for the CSCW lab! The weserver components are located in the `Desktop` under `cscw-lego` directory in the given server, if it run on any issues, please use the specification in setting up guide.

Quick Navigation:
* [**Setting up Webserver**](https://github.com/CSCWLab2015/webserver/wiki/Setting-up-Webserver)
* [**System Overview**](https://github.com/CSCWLab2015/webserver/wiki/System-Overview)
* [**Credentials**](https://github.com/CSCWLab2015/webserver/wiki/Front-end-authentication-credentials)
* [**RESTful endpoints list**](https://github.com/CSCWLab2015/webserver/wiki/Backend-API)
* [**Technical Details**](https://github.com/CSCWLab2015/webserver/wiki/Technical-Details)

The lab goal is to create an industry 4.0 system where different clients connect to a website requesting some letters to be printed, this information will be passed later to the Lego Convey belt where they should be printed. Meanwhile, status of the printing process is passed to the AR team which will represent such information in their tool.

The web server will be responsible for handling the communication between the Nxt (devices responsible to communicate with the Lego) and the AR (Augmented Reality) team. 

There are three parts in the webserver

1. Frontend: Handle the visualization and interactivity between user and the system
2. Backend: Handle the logic and also the interface with the bluetooth router module
3. Router: Handle the communication between the nxt modules, built by nxt team. For more information, please refer to [Wiki of NXT](https://github.com/CSCWLab2015/nxt/wiki)

It will be getting requests from the clients regarding the letters, will forward information to the Nxt, follow up with them regarding current printing status and if there are any errors. On the other side, passing current status information to the AR team whom will use such information for their tool.

This wiki will provide the documentation for the building components of the server, expected output and how to handle requests, in addition to the criteria of passed information between communicating parties.