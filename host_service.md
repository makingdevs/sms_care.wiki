# Requirements for hosting

Only you need to install ruby and postgresql(maybe this database can change). We recommend install ruby with [rbenv](https://github.com/rbenv/rbenv) and install all the gems with bundler.

You can use [Heroku](https://www.heroku.com) to easily install the app only pushing the branch master and made the deploy from the dashboard. We recommend you check the Heroku documentation for more information.

**Note:** You need to add an environment variable to your heroku instance to take the database: `DATABASE_URL = postgres://....`