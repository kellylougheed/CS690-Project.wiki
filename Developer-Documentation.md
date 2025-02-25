If you would like to develop this application on your local machine, please follow these instructions.

## Environment

* Create a .NET environment on [GitHub Codespaces](https://github.com/codespaces)
* On the command line, run `git clone https://github.com/kellylougheed/CS690-Project`

## Testing the application

* On the command line, change directory into the solution folder with the command `cd GratitudeJournal`
* Run the command `dotnet test` to see if the tests are passing or not

## Running the application

* On the command line, change directory into the solution folder with the command `cd GratitudeJournal`
* Then change directory into the project with the command `cd Journal`
* After that, run the command to run the project: `dotnet run`

## Developing the application

This repo does not allow direct commits to the main branch. Therefore, if you wish to make changes, in your development environment:

* Create a branch to change the code
* Run the tests following the directions above
* Commit to git and push your branch
* Create a pull request

## Creating a release

* On the command line, change directory into the solution folder with the command `cd GratitudeJournal`
* Run the command `dotnet publish`
* Change directory with `cd Journal/bin/Debug/net8.0/`
* Add an `idea-database.txt` file with `touch idea-database.txt` and paste in [a few ideas](https://github.com/kellylougheed/CS690-Project/blob/main/GratitudeJournal/Journal/idea-database.txt)
* Zip up all the files with `zip -r GratitudeJournal.zip *`
* Create a new release in GitHub with a new version number and notes about the changes, and include your new zip file

