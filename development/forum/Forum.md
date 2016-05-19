As the name indicates the site is basically an online forum where topics are set and participants discuss on those topics through commenting. Wordpress provides a number of forum plugins and for _light_ needs we will be using the **[bbPress](http://bbpress.org/)** plugin.

## bbPress Installation
To install the bbPress to our Wordpress installation (on our local development machine):
1. Download the latest bbPress zip file from https://bbpress.org/download/
2. Once the download is done extract it to your file system.
3. Copy to the extracted `bbpress` folder to the project plugins directory at `~/Projects/wordpress/acgf/wp-content/plugins`.
4. From the root folder of your project startup your docker containers; `docker-compose up`. _(Make sure docker is running before you spin up the containers)_
5. The go to the admin pages of the site in your browser, `http://localhost:8181/wp-admin` and provide your admin credentials.
6. Once you have signed in, you will be presented with the Wordpress admin dashboard. From the links in the left hand-side, go to on the `Plugin > Install Plugins` page.
7. On that page you will see all the plugins in the system, find `bbPress`and click on the `activate` link. This will take you to the bbPress about page.

Next we need to [setup our Wordpress site](Wordpress-Settings̨) for bbPress.

Installing the `bbPress` plugin adds three menu items to the left hand-side admin links.

[![bbPress admin Links](images/bbPress_admin_links.png)](images/bbPress_admin_links.png)

The `Forums` link leads to the page that lists all forms on the site. For our purposes there should only be one form, i.e. **Africa Cattle Genomics**. We can create this forum using the `New Forum` button found at the top of the page.

## Wordpress Settings
Now that we have installed the `bbPress` plugin, we need to setup our Wordpress installation to:
  1. Allow users to register
  2. Provide readable (prettier) Permalinks

### Allowing users to register in Wordpress
To allow users to register on the site follow these steps:

  1. From the Wordpress admin dashboard in the left hand-side, click on the `Settings` link. This will open up the `General` sections of the settings.
  2. On the settings page find the option `Membership`, select the checkbox to allow anyone to register. By default, registered users will have a role of `Subscriber` but that will be changed in the `bbPress` settings.


### Setting up readable Permalinks
To provide readable Permalinks follow these steps:

  1. From the Wordpress admin dashboard in the left hand-side, click on the `Settings` link. This will open up the `General` settings but for setting up the Permalinks go to the `Permalinks` section.
  2. A recommend setting for `bbPress` is to choose the `Post Name` option from the `Common Settings` options. Select that and save your changes.

To see if everything is working as expected, visit the `Forums` page at [http://localhost:8181/forums](http://localhost:8181/forums).

[![Forums Page](images/forums_page.png)](images/forums_page.png)


## bbPress Settings
Although most of the default **bbPress** settings would work just fine for a typical forum. It is a good idea to change some of the them to fit our needs.

### Main Settings
To edit the main settings of bbPress, follow these steps:
1. From the admin dashboard, go to `Settings > Forums`.
2. Under the `Forum User Settings` section increase the `Throttle Posting` option to `30` seconds to prevent users from creating duplicate posts by clicking the submit buttons several times.

We need not change any of the other options but it is a good idea to go through them and make adjustments as needed.
