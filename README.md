# Radio-hub
#### Description: this is a simple app that that allows the user to play radio stations
 via the functions exposed by the radio-browser api on their desktop and has been made to be visually compact to not occupy large portions of the user's window as it is meant to play in the background. it is made using some tailwind css,electron js and react js along with the radio-browser for node js library on github at this link:(https://github.com/nepodev/radio-browser) which uses the radio-browser api and directly fetches results from the radio-browser api for the search page. to start the app directly from the source code use npm start in the terminal after opening the radio-hub folder and to get the  app use npm run make

##home page 
The key components of the project are the renderer.jsx file which contains the key react elements for global elements which need to be accessed by a variety of functions that are not always in the same page and define
the core way that the app is displayed to the user. The bulk of the app is contained within the home.jsx page which contains the UI components that the user will spend most of their time interacting with including a spinning disk animation which is done entirely in css and took quite a bit of time to make as im not very familiar with css animations. This page allows the user to pause,play,skip,like and fetch a new **random** radio station. due to the very large number of radio stations in the API some stations wont have a valid URL or may throw an error when attempted to play. In this case the user can just press skip or the new station button to continue. Generally any station in English has no problem with its URL.


<img width="538" height="536" alt="image" src="https://github.com/user-attachments/assets/9b826a82-fd7a-40b1-b952-7f21aa85d552" />


##Favorite stations:

This page contains all stations that the user has favorited to view later and stations can be favorited from the home page and can be deleted both from the home page and the favorites page. The data is stored in an SQLite database in the user's appdata folder.


<img width="523" height="534" alt="image" src="https://github.com/user-attachments/assets/ccd5b2c9-eed2-43b7-baa4-f645662e11de" />


##search page:

This page directly queries the radio-browser api as the library used for other pages simplifies things but does not allow for more complex searching with multiple search fields where as the original api does. The user can enter the relevant search
details they want to use in the fields provided and the backend handles any empty fields and excludes them to avoid anomolous behaviour.


<img width="528" height="534" alt="image" src="https://github.com/user-attachments/assets/6355f37f-6b93-4084-877f-fe3bef06d80c" />




##recent page:

this page stores all the stations recently visited by the user  and allows the user to go back to them if they choose. it utilizes some shared functions and variables from the radio-context file and the radioCard component. The data is stored in an SQLite database in the user's appdata folder.

<img width="519" height="466" alt="image" src="https://github.com/user-attachments/assets/3195d4da-8f27-4ed3-b002-0508fd071844" />




##components:

the components are any element that needs to be used across the app's pages. these components are the navbar and the radioCard which contains details about each station and allows for them to be played. The radioCard component is used in both the search page,recent and favorites page. 

##radio context

The radio-context.jsx file contains the bulk of the logic in the app and handles the majority of functions used in all other pages. this uncludes fetching,filtering,pausing,playing and tracking shared variables across all pages and components and a few other functions.

##main.js and preload.js:

main.js  creates the window the user can view and manages 3 functions that react cannot natively handle as they require features of node js instead of a front-end framework like react. main.js routes the calls to these functions between radio-context.jsx and preload.js which stores the actual function calls and api communication. this is done using an ipc handler/renderer and a context bridge.

###other files:

most other files contain the configurations and libraries used in the app so that electron can correctly manage them and succesfully package the app without including unnecessary libraries that were only required during development.
