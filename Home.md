The documentation for this Moodle plugin can be found at
https://docs.moodle.org/28/en/BTEC_marking
See the roadmap page on the right for possible future features

## Uninstalling
The Moodle interface does not include any way of uninstalling (or disabling) advanced grading plugins (a bit of an oversight which is described in detail here
https://tracker.moodle.org/browse/MDL-40473
). 

A user of the BTEC grading plugin posted the following instructions for uninstalling. (I use MySQL Admin instead of Adminer but it does the same thing)

1. Install My Adminer plugin (this allows access to the database from within Moodle)

2. SSH into moodle and remove the 'btec' folder from /moodle/grade/grading/forms

3. Remove the entry from mdl_config_plugins  where plugin='gradingform_btec'

4. Finally remove three tables that where created when the btec plugin is installed.  They all begin with "mdl_btec".   This needs to be done to allow the plugin to be reinstalled.
