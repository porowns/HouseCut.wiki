Work in progress.

Installing Dependencies

1. Install Node ([Link Here](https://nodejs.org/en/download/))

2. Install Android Studio ([Link here](https://developer.android.com/studio/index.html))

3. Download the Project ([Link here](https://github.com/porowns/HouseCut/archive/master.zip))

Starting the Backend

1. Make sure you have downloaded Node
2. Open the Command Console and navigate to the server folder (Inside the downloaded project)
3. Run "npm install" if this is your first time running.
4. Run "npm start"
5. Server should be running, to test, run "npm test"


Starting the Frontend

1. Open Android Studio
2. In the toolbar, go to File > Open.. , then navigate to the downloaded repository, and within the main Housecut folder, open the "housecut" folder as an Android Studio project.
3. Hit the Run button on the toolbar (or hit Shift + F10). 
4. If you have not already done so, Create a New Virtual Device by hitting the button that says so at the bottom of the popup window.
5. Select the device you've created
6. Once the emulator is running, depending on your computer, you may have to hit the run button again to run the actual app.
7. Make sure the Server (Backend) is running! Otherwise, the functions that call the server (Login, Register, etc...) will not work.