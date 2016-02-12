As mentioned in the home page, the Webserver are located in the Desktop under `cscw-lego` directory in the given server. However, if it ran on any issues, please refer to the following guide.

In this guide, we will show you on how to set-up the components of webserver in **Windows 10**. To run the webserver, please follow this steps.

1. Make sure to have the latest `npm` and `node` version installed in the computer. And also mysql server is installed and running. ![node-npm](https://raw.githubusercontent.com/CSCWLab2015/webserver/master/backend/res/node-npm.png)
2. From a Command Line editor or Powershell, run `npm install` in both `backend` directory.
3. Restore the database from `db` directory to mysql server.
4. Double check the database configuration `mysqlOptions`  in `backend/json/backend.json`
4. Run the backend by running `node endpoint.js`. If it is running successfully, it will log the successful connection message in command line. ![backend](https://raw.githubusercontent.com/CSCWLab2015/webserver/master/backend/res/backend.png)
5. In different Command Line or Powershell window, open up `frontend` directory and run `npm install` there and wait until it completes.
6. From the `frontend`, run `npm start` to compile (you can also compile it in production mode so that the codes will be minified, by running `npm start` with `NODE_ENV=production`).
7. It should be running automatically if there is no compilation error (you can also serve the compiled file from `build` for dev release or `release` for production release for future reference). ![frontend](https://raw.githubusercontent.com/CSCWLab2015/webserver/master/backend/res/frontend.png)
8. At this point, you should be able to launch the interface from `localhost:3000`
9. In order for the nxt modules to be able to communicate to each other, we need to run the router. Open up another window Command Line or Powershell window, and navigate to `router` directory.
10. Make sure the three nxt modules are paired with your computer. If it is not paired, you can pair them from `Bluetooth Settings` menu, where you can find by searching in Start menu.
11. When it is paired, it will look like the following: ![bluetooth](https://raw.githubusercontent.com/CSCWLab2015/webserver/master/backend/res/bluetooth.png)
12. After the paired is donce successfully, check the COM port of the bluetooth, by clicking `More Bluetooth Options` and click the `COM ports` tab.
13. You should be able to see the COM port assigned to each module, just like the following:
![com](https://raw.githubusercontent.com/CSCWLab2015/webserver/master/backend/res/com.png)
14. Take note the `Port` in its column with `Outgoing` direction and the name that contains `'Dev B'`.
15. Open up `router` directory, and edit `config.json` accordingly with the correct `bluetooth_port`.
16. Save the changes and run the `router_windows-amd64.exe` from Command line or Powershell window.
17. If there is some semaphore timeout or any error at all, try again but wait for at least 15 seconds. If it still failed, try to remove the pair and pair the device again. (make sure to check the COM port again, as it will be assigned differently)
18. Wait until `Started HTTP Server.` message in the appeared in the command line, and the `router` is ready to serve the `backend`.
19. At this stage, you are pretty much done, and you can check the web interface from `localhost:3000` from your web browser. For Authentication details, please refer to the [Credential page](https://github.com/CSCWLab2015/webserver/wiki/Front-end-authentication-credentials)