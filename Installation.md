# Installing Dependencies

1. Download and install Java on your system : [https://www.java.com/en/download/](https://www.java.com/en/download/)
1. Download and install Node.js on you system: [https://nodejs.org/en/download/](https://nodejs.org/en/download/)
1. Download and install Arduino Software on your System: [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) (For the control features)

# Installing Neptune from the Package Manager

1. Open the command line and run `npm install -g Neptune`
1. You should be able to start Neptune by typing `start-neptune` in the command line. 

**Note:** You will need administrator privileges for this to work ( `sudo start-neptune` in a unix like system ).

# Installing Neptune from Source

1. Clone the repository or download the zip and extract into your machine.
1. Open the command line and change the working directory to where you cloned Neptune on your machine.
1. Once inside the Neptune directory and run `npm install`. This will make the Nodejs package manager install all the dependencies onto your machine for Neptune to work.
1. Once all the dependencies are installed, run `npm link`. This will install a symbolic link that will allow you run the program using the command `start-Neptune` on your command line.

# Starting Neptune

1. In the command line run `start-Neptune` to start the Neptune nodejs server.
1. Alternatively you can change your directory to where Neptune is located and run `npm start`. This will start a background Nodejs server which can be accessed via browser.
1. You can then open the browser at [http://localhost:3000](http://localhost:3000) once the background process notifies you that it's listening in on the port 3000.

**Note:** We recommend using Chrome or Chromium for full feature support.

