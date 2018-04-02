## Changes do not save when I edit a content type.

You most likely need to increase the **max_input_vars** to around 4000. You can do this in one of two ways,

1) Change the variable in php.ini file

```
max_input_vars = 4000

```

2) Create a .user.ini file in the Joomla root directory and add the code beloe

```
max_input_vars = 4000
suhosin.post.max_vars = 4000
suhosin.request.max_vars = 4000

```

## HTML does not save when changing text in WSYWIG editor

https://www.joomla-monster.com/documentation/joomla-tutorials/how-to-stop-joomla-editor-from-cleaning-some-html-elements

## Visual display of the Tabs is not correct.

Go to the correct **From & Content Type** and make sure that all the **TAB** **Group Identifier's** are _"cck_tabs2"_