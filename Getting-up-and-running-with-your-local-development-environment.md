##  1. Install local development environment
* Why? So you can work destructively, and make changes and updates with confidence, without breaking your live site (cowboy coding)
* Recommended: Download [Local by Flywheel](https://local.getflywheel.com/) and open the application once it's installed on your computer
* You will be prompted to install a new WordPress site — be sure to choose a PHP version >= 7.1.3
* Then, [SSH into Local](http://local.getflywheel.com/community/t/how-to-ssh-access/464) to complete step #2
## 2. Install the necessary software for our theme	
Here's the software we need:
* [Composer](https://getcomposer.org/)
* [node](https://nodejs.org/)
* [yarn](https://yarnpkg.com/en/)
* [git](https://git-scm.com/)

Here are the steps:
1. Run the commands here: https://local.getflywheel.com/community/t/add-npm-yarn-and-git-tools/2254
    * If you are getting the error message _"Package 'yarn' has no installation candidate"_, try running `npm install yarn -g`
2. Install Composer by running the command below:
    * `curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer`
    * If that doesn't work, try the commands here: http://local.getflywheel.com/community/t/permissions-for-composer-installs/2253

## 3. Get started with version control
* Create [Github](https://github.com/) account	
* Install git client
    * [Github desktop app](https://desktop.github.com/)
* Create first PR
    * **Fork**: copy the repository you want to make changes to, to _your_ Github account
    * **Clone**: download your copied repository to your local computer
    * **Branch**: create a new "folder" for the changes you're going to make
    * **Commit**: save your changes
    * **Push**: send the changes you made on your local computer to Github
    * **Request** (PR): send a request to the original repository you copied, to _pull in_ the changes you made in your copy

***

References:
* http://local.getflywheel.com/community/t/windows-help-im-getting-a-bios-error-about-vt-x-amd-v-during-installation/426