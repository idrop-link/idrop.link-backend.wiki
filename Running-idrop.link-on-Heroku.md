Note: The following guide assumes you have an Heroku account and you are logged in (`heroku login`).

## Setup
Open up a terminal. Change the directory to wherever you have downloaded/checked out idrop.link. Run `heroku create` to initialise the project with heroku. Then push the code via `git push heroku master` to heroku.

If you'd open the app right now, you'd get an **Application Error**. We need to configure the database connection. The app uses environment variables to control the database access. So if you like, you can register a free MongoDB instance on mongolab or such. Please note that the database has to be called ***idroplink*** or otherwise the app won't find the database. You then get something like `mongodb://<dbuser>:<dbpassword>@<somestring>.mongolab.com:39088/idroplink` from the database provider.

## Starting the app
Run `heroku ps:scale web=1` to create a dyno and let the app run.

## Common Problems
To debug the problems you might experience, type `heroku logs --tail` and go through the listed problems below. Please note: Github Issues are not meant to help you with your problems.

### TODO