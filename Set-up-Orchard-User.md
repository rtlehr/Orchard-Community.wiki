## Using the SEBLOD User Bridge

In order to display the users page in the front-end, you need to configure the SEBLOD User Bridge

**the plug-in is called:** Joomla! User Object Plug-in for SEBLOD

https://www.seblod.com/resources/tutorials/using-the-seblod-user-bridge

## Displaying a front-end Joomla! User registration Form

Be sure to select **Orchard User** instead of **User**

https://www.seblod.com/resources/manuals/going-further/displaying-a-frontend-joomla-user-registration-form

## Set up user registration

Go To **System** > **Global Configuration**

Click on **Users**

Set **Allow User Registration** to **Yes** 

## Set up menus

Go to **Menus** > **Main Menu** (or the menu of your choice)

### New Registration Menu Item

Allow a user to register on your site 

Click **New**

Enter **"Register"** into **Menu Title** (or choose a title you would like)

**Menu Item Type** > **SEBLOD 3.x** > **Form**

**Content Type (Form)** choose **Orchard User**

**Access** choose **Guest** (this will hide the Registration option when the user is logged in)

### Edit Profile

Allow members to edit their profile

Click **New**

Enter **"Edit Profile"** into **Menu Title** (or choose a title you would like)

**Menu Item Type** > **Users** > **Edit User Profile**

**Access** choose **Registered** (this will hide the menu item users, not logged in)

### View Profile

Allow members to view their profile

Click **New**

Enter **"View Profile"** into **Menu Title** (or choose a title you would like)

**Menu Item Type** > **Users** > **User Profile**

**Access** choose **Registered** (this will hide the menu item users, not logged in)


