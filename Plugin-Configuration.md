= Plugin configuration =

After installation login as admin and go to the administration section. Choose "Plugins options"

![](https://github.com/openmeetings-extras/openmeetings-redmine-plugin/blob/master/wiki-images/OMRedmine1.png)

If the plugin installation is successful, you can see the plugin in the plugins list. Click "Configure" link to continue.

![](https://github.com/openmeetings-extras/openmeetings-redmine-plugin/blob/master/wiki-images/OMRedmine2.png)

Now you should configure Openmeetings connection attributes: url, login and password. Make sure that the user has calling SOAP permissions. If you want to test the plugin without installing Openmeetings don't change attributes.

![](https://github.com/openmeetings-extras/openmeetings-redmine-plugin/blob/master/wiki-images/OMRedmine3.png)

Save changes and return to the administration section. Select "Roles and permissions".

![](https://github.com/openmeetings-extras/openmeetings-redmine-plugin/blob/master/wiki-images/OMRedmine4.png)

In this step you shoud add permissions to the roles. For example, users with the manager role will be allowed to enter the conference and moderate it; users with the developer role will be allowed to enter the conference only.

![](https://github.com/openmeetings-extras/openmeetings-redmine-plugin/blob/master/wiki-images/OMRedmine5.png)
![](https://github.com/openmeetings-extras/openmeetings-redmine-plugin/blob/master/wiki-images/OMRedmine6.png)

After adding permissions to the roles go to the project settings and select "Modules" tab. Use "Conference" checkbox to enable/disable conference in your project.

![](https://github.com/openmeetings-extras/openmeetings-redmine-plugin/blob/master/wiki-images/OMRedmine8.png)

After that you can use Openmeetings conference directly from Redmine

![](https://github.com/openmeetings-extras/openmeetings-redmine-plugin/blob/master/wiki-images/OMRedmine10.png)
