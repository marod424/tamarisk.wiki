### GitHub Account
1. Sign up for a [GitHub account](https://github.com/) (if you don't already have one)
2. Reach out to [marod424](https://github.com/marod424) to become a collaborator of the [tamarisk repo](https://github.com/marod424/tamarisk)
3. Accept the invitation email granting you collaborator access

### Clone Repository
#### CLI
1. [Download git](https://git-scm.com/downloads) for your OS
2. Navigate to a local directory of your choice (e.g. ~/projects/) `cd ~/projects/`
3. Clone the repository `git clone https://github.com/marod424/tamarisk.git`
4. Open the tamarisk project in an IDE of your choice ([Intellij](https://www.jetbrains.com/idea/) recommended)

#### GUI
(Optional) If you prefer a GUI over a CLI
1. Download a version control GUI application of your choice (e.g. [GitHub Desktop](https://desktop.github.com/))
2. Follow the [documentation](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/cloning-a-repository-from-github-to-github-desktop) to clone a repository
3. Open the tamarisk project in an IDE of your choice ([Intellij](https://www.jetbrains.com/idea/) recommended)

### Run the Application
The following steps are specific to Intellij, but should parallel other IDEs.
1. Make sure the _MyApp_ configuration is selected in the dropdown between the build (green hammer icon) and run (green play icon) buttons
2. Click the _Run_ button
3. The bottom drawer should open to the _Run_ tab with a log of the resultant output
4. You should get a DB connection error, which we discuss in the next section

#### Connecting to a Database
The code base expects a MySQL connection to run.
1. Please check out the [MySQL Quickstart](https://github.com/marod424/tamarisk/wiki/MySQL-Quickstart) wiki for detailed instructions on how to connect to a local MySQL DB.
2. Once you have a local connection, with a _tamariskdb_ schema, update the following fields in the [application.yml](https://github.com/marod424/tamarisk/blob/trunk/src/main/resources/application.yml) file:
    * **url** `jdbc:mysql://localhost/tamariskdb`
    * **username** `<your new username (hopefully not root)`
    * **password** `<your new password>`
  * **(Caution!)** Do not commit this file to version control as everyone has a different local username and password

#### Opening the application
Once your server is properly connected to the DB, you are ready to re-run and open the application.
1. Run the application
2. In the run console look for the following log, `Tomcat started on port(s): 8080 (http)`, to confirm that your application is up and running.
3. Open your browser and navigate to `http://localhost:8080/`
* **localhost** references your local machine ip (127.0.0.1)
* **8080** is the server port as configured in the [application.yml](https://github.com/marod424/tamarisk/blob/trunk/src/main/resources/application.yml) file.

### Collaborate
You are ready to begin contributing to the repo!
#### Not sure where to begin? 
Check out the [wiki home page](https://github.com/marod424/tamarisk/wiki) to familiarize yourself with the project and community of other collaborators.
#### Ready to start coding?
Please check out the [GitFlow Quickstart](https://github.com/marod424/tamarisk/wiki/GitFlow-Quickstart) for detailed instructions on how to properly implement code into the repo.
