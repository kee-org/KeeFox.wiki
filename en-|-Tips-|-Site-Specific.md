## You can configure individual websites to work better with KeeFox.

KeeFox 1.2 adds the ability to change some settings for specific web sites. There are options to change:
* Whether KeeFox offers to save passwords
* Whether specific forms should be auto-filled and prompt to save passwords (useful if a form is unusual and KeeFox does not detect it correctly or if KeeFox detects it when it should not)
* Whether KeeFox automatically scans the web pages for new forms that appear after the page tells Firefox that the page is "finished loading"

NB: A form that is found via automatic scanning after the page has finished loading can not be auto-filled or auto-submitted - you must manually click the matched login button on the KeeFox toolbar.

In the screenshot below you can see that we have enabled the "monitor each web page for new forms" option (this configuration is bundled with KeeFox because it's such a popular website)

![Screenshot of site-specific options dialog](https://github.com/luckyrat/KeeFox/wiki/images/site-specific-options.png)

The greyed out details show how that site is configured if you don't override the configuration here.

Future versions of KeeFox will probably add extra options here. Essentially, anything where it makes sense to be able to change it based upon the site being accessed is a candidate for being added to this options dialog.

Feel free to discuss any ideas or suggestions on the [forum](http://keefox.org/help/forum).

### Deleting site options

It's not currently possible to delete a site from the list but you can disable it by simply ensuring that each of the checkboxes on the left are unticked.

Technically, you could edit the JSON config file in about:config but you'll have to be very careful to avoid breaking KeeFox. If you're sure you know what you're doing and _really_ like things to be tidy extensions.keefox@chris.tomlinson.config is the key you're looking for; you'll need to restart Firefox after changing this.