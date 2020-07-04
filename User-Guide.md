# User Guide

## TABLE OF CONTENTS
* [INSTALLATION](#installation)
* [RUNNING THE SYSTEM](#running-the-system)
* [WALKTHROUGH](#walkthrough)

## INSTALLATION
First, [install Meteor](https://www.meteor.com/install).

Second, go to [https://github.com/softwarewarriors/taskjeeves](https://github.com/softwarewarriors/taskjeeves), and click the "Clone or download" button to download your new GitHub repo to your local file system.  Using [GitHub Desktop](https://desktop.github.com/) is a great choice if you use MacOS or Windows.

Fourth, cd into the app/ directory of your local copy of the repo, and install third party libraries with:

```
$ meteor npm install
```

## RUNNING THE SYSTEM
Once the libraries are installed, you can run the application by invoking the "start" script in the [package.json file](https://github.com/softwarewarriors/taskjeeves/tree/master/app/package.json):

```
$ meteor npm run start
```

The first time you run the app, it will create some default users and data. Here is the output:

```
=> Started proxy.
=> Started MongoDB.
I20200628-12:12:54.595(-10)? Creating the default user(s)
I20200628-12:12:54.626(-10)?   Creating user admin@foo.com.
I20200628-12:12:54.683(-10)?   Creating user john@foo.com.
I20200628-12:12:54.756(-10)? Creating default tasks.
I20200628-12:12:54.757(-10)?   Adding: First Task (john@foo.com)
I20200628-12:12:54.792(-10)?   Adding: Second Task (john@foo.com)
I20200628-12:12:54.794(-10)?   Adding: Third Task (admin@foo.com)
I20200628-12:12:54.795(-10)?   Adding: Fourth Task (admin@foo.com)
I20200628-12:12:54.797(-10)? Creating default data.
I20200628-12:12:54.797(-10)?   Adding: admin@foo.com
I20200628-12:12:54.831(-10)?   Adding: john@foo.com
=> Started your app.

=> App running at: http://localhost:3000/
```


### VIEWING THE RUNNING APP LOCALLY
If all goes well, the template application will appear at [http://localhost:3000](http://localhost:3000).  You can login using the credentials in [settings.development.json](https://github.com/softwarewarriors/taskjeeves/tree/master/config/settings.development.json), or else register a new account.

### ESLint
You can verify that the code obeys our coding standards by running ESLint over the code in the imports/ directory with:

```
meteor npm run lint
```

## WALKTHROUGH
The following sections describe the major features of this template.

### Directory structure
The top-level directory structure is:

```
app/        # holds the Meteor application sources
config/     # holds configuration files, such as settings.development.json
doc/        # holds developer documentation, user guides, etc.
.gitignore  # don't commit IntelliJ project files, node_modules, and settings.production.json
```

This structure separates documentation files (such as screenshots) and configuration files (such as the settings files) from the actual Meteor application.

The app/ directory has this structure:

```
client/
    main.html       # The boilerplate HTML with a "root" div to be manipulated by React.
    main.js         # Import startup files.
    style.css       # The boilerplate CSS.

imports/
    api/            # Define collections
        task/       # The Task collection definition
        user/       # The User collection definition
    startup/        # Define code to run when system starts up
        client/     # Client-only
        server/     # Server-only
    ui/             # Define code that details the UI
        components/ # Contains page elements, some of which could appear on multiple pages.
        layouts/    # Contains top-level layout (<App> component).
        pages/      # Contains components for each page.

node_modules/       # managed by npm

public/             # static assets go here.
    images/         # Contains images available to the public.
    themes/         # Contains themes available.

server/             # Server specific files go here.
    main.js         # Import the server-side js files.
    policy.js       # Import the browser policy js files.
```

### Import conventions
This system adheres to the Meteor guideline of putting all application code in the imports/ directory, and using client/main.js and server/main.js to import the code appropriate for the client and server in an appropriate order.

### Application functionality
The application implements a simple CRUD application for managing "Stuff", which is a Mongo Collection consisting of a name (String), a quantity (Number), and a condition (one of 'excellent', 'good', 'fair', or 'poor').

By default, each user only sees the Stuff that they have created.  However, the settings file enables you to define default accounts.  If you define a user with the role "admin", then that user gets access to a special page which lists all the Stuff defined by all users.

#### Landing page
When you retrieve the app at http://localhost:3000, this is what should be displayed:

![](https://raw.githubusercontent.com/softwarewarriors/taskjeeves/master/doc/Landing.JPG)

The next step is to use the Login menu to either Login to an existing account or register a new account.

#### Login page
Clicking on the Login link, then on the Sign In menu item displays this page:

![](https://raw.githubusercontent.com/softwarewarriors/taskjeeves/master/doc/SignIn.JPG)

#### Register page
Alternatively, clicking on the Login link, then on the Sign Up menu item displays this page:

![](https://raw.githubusercontent.com/softwarewarriors/taskjeeves/master/doc/Register.JPG)


#### Add Task page
After logging in, here is the page that allows you to add new Tasks:

![](https://raw.githubusercontent.com/softwarewarriors/taskjeeves/master/doc/AddStuff.JPG)

#### List Tasks page
After logging in, here is the page that allows you to list all the Tasks you have created:

![](https://raw.githubusercontent.com/softwarewarriors/taskjeeves/master/doc/Tasks.JPG)

You click the "Edit" link to go to the Edit Task page, shown next.

#### Edit Task page
After clicking on the "Edit" link associated with a task, this page displays that allows you to change and save it:

![](https://raw.githubusercontent.com/softwarewarriors/taskjeeves/master/doc/Edit.JPG)
