This document will assist developers with replicating the development environment for the VacationApp project.

### SDK's & Tools
* Install .NET SDK Version 8 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in your linux distribution
* Install Git from the official page Git [GIT](https://git-scm.com/) or through packages in your linux distribution
***
### Clone the repository to your local environment
* Run the following command to clone the VacationApp repo to your local environment
  * `git clone https://github.com/dngrwllrbnsn/CS690-VacationApp`
***
### Testing
* CD into the solution folder
  * `cd VacationApp`
* CD into the VacationApp console project
  * `cd VacationApp`
* Run the test command
  * dotnet test
If you can see the tests passing, you are successfully in the development environment.
***
### Running
* Go inside the project directory
  * `cd VacationApp` CD into solution
  * `cd VacationApp` CD into project
  * `dotnet run`
***
### Development
The VacationApp repository is protected so that you cannot directly commit to the main branch. Please follow the steps below to contribute to the project:
* Create a branch
* Make changes/edits
* Test locally & make sure tests pass
* Commit/push your branch
* Create a pull request
***
### Making a release
* Inside the solution directory
  * `dotnet publish`
  * copy/paste `'trips.txt'` file to the publish folder noted in the output of the command
  * `zip -r VacationApp.zip *` to create the zip file of the executables
* Create a new release in GitHub with the appropriate version number and notes
