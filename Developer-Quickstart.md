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

#### Connecting to a DB
The code base expects a MySQL connection to run.
1. Download and install [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) for your OS. 
* This will allow you to run a local MySQL server.
2. Download [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) for your OS.
* This will allow you to connect to either a local or remote MySQL server.
* This will also allow you to create a schema for your local tamarisk database.
3. In MySQL Workbench, create a new MySQL connection with the following:
* **hostname ** `127.0.0.1` (your local IP address)
* **port** `3306`
* **username** `root`
* **password** leave this blank, as MySQL defaults an (insecure) root user with no password


install homebrew
install mysql
start mysql server $ brew services start mysql
myysql -u root
create user with password and grant privileges

### Contributing to the Repo
Create your own local branch
Create a remote branch to track for your local branch
When you commit changes locally push to your remote when you ready
Create a pull request to the trunk of this repository (marod424/tamarisk) from your remote branch
The PR will be reviewed, and if approved, merged into the trunk.
It is recommended to keep up to date with the trunk in your local branch. So merge any trunk updates into your local branch when you would like the updates.
Resolve merge conflicts when they arise.