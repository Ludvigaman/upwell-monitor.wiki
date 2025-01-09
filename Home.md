# Set-up
**IIS**
**(Doesn't work ATM, since there are no releases built yet)**
1) Create a new Site in IIS for: </br>
Front-end</br>
Back-end</br></br>
2) Move the corresponding content from the Front-end / Back-end folders to their corresponsing IIS folders.</br>
3) Update the appsettings.json (back-end) file with your own application credentials; as well as eventual whitelist?
4) Update the appsettings.json (front-end) inside the /assets folder, to point to your correct backend url and port.
5) Update the constants.ts in the front-end, with the API url and the whitelist.
6) Done?