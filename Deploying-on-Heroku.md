Heroku makes deploying your Irving application easy.


# Create a new application
Once you've created an account and logged into Heroku, from the dropdown, "Create a new app" and give your new application a name.
[[https://github.com/alleyinteractive/irving/blob/production/documentation/screenshots/heroku-deploy/heroku-connect-repo.png|alt=Create your application]]

# Connect Repo
From the "Deploy" tab, connect your repo using your favorite platform.
![](https://lh3.google.com/u/0/d/1hOi2VUJXDnO6uMYmyNlJ1hZLaC8Qo9pP=w1920-h946-iv1)

# Set Environment Variables
Under "Settings" you'll see the "Config Vars". Reveal the config vars, and enter your `API_ROOT_URL` and `ROOT_URL`.
![](https://lh3.google.com/u/0/d/1s-H5mLZRglFSf2oN1PzHl-d5Gngp3Oip=w1920-h946-iv1)

## Other settings
There may be other environment variables or domains you want mapped in Heroku. Refer to the official [Heroku docs](https://devcenter.heroku.com/articles/getting-started-with-nodejs) for more info.

# Initial Deploy
Once you've setup your app, you can do the initial deploy (and optionally auto deploy).
![](https://lh3.google.com/u/0/d/1RM1s_bsd-Jp27TrYl6RCrlJbtL8UQfG2=w1920-h572-iv2)

You'll see the build output in the console. Assuming your build doesn't have any errors, you'll see a success message!