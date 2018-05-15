This plugin allows site administrators to trigger external actions such as an http request or email when certain events happen in Moodle. Filters can be added to check if the event meets certain conditions and actions(email/http post) can include information contained within the Moodle event. Lookups can also be added to the workflow to allow information not contained within the Moodle event to be exposed to the external action.

# Create a new listener
## Describe Listener and choose event to monitor.
1. As an admin, go to _Site administration > plugins > Admin tools >  Event Trigger_

2. Press "Add new trigger workflow"

[[https://raw.githubusercontent.com/wiki/catalyst/moodle-tool_trigger/images/addnewworkflow.png|alt=Add new workflow]]

3. Give the trigger a name/description to help you remember what it does.

4. Search for an event to monitor and select it. This is a searchable list, if you enter the text "graded" you will see a list of related events.

[[https://github.com/catalyst/moodle-tool_trigger/wiki/images/searchevent.png|alt=Search event image]]

## Manage workflow steps.
There are 3 types of steps:
* Filter - Ability to check if the event meets certain conditions before processing it.
* Lookup - Most core events only contain a small amount of information, this allows you to obtain extra information from Moodle to pass to the trigger/action. (for example a users email or the course fullname)
* Trigger - this is an action such as an external HTTP post or email and should typically be the last step in your workflow.

### Add an Http Post trigger
1. Press "Add workflow step"
2. Choose "Trigger" -> "Http Post"

[[https://github.com/catalyst/moodle-tool_trigger/wiki/images/addworkflowstep.png|alt=Add workflow step]]

3. Enter a name/description to help you remember what it does.
4. Enter the url.
5. Enter the http headers/parameters that should be used.

## Trigger variable templates 
When developing the action/ trigger workflow steps, you can include a range of variables contained from the event or from the lookups by using the format {fieldname} for example if you wanted to include user information in the http post parameters you would enter:
> param1={useremail}&param2={userfirstname}

and the users email and firstname would be passed to the external url with the names "param1" and "param2"

## Event Processing.
This plugin relies on a scheduled task to process events. You must have cron running on your site - Moodle recommends that cron is run every minute - see: https://docs.moodle.org/en/Cron

If using Moodle 3.3 and higher you can trigger tasks manually, as an admin go to _Site administration > Server > 
Scheduled tasks_ and you will see 2 tasks for the tool_trigger plugin.
* \tool_trigger\task\cleanup - this is responsible for deleting information about processed events (configurable by the admin - set to 24 hours by default.) - by default this task is set to run daily.
* \tool_trigger\task\process_workflows - this task is responsible for checking to see if any events are in the queue for processing. This is set to run every minute (as long as your overall cron process runs at least every minute)
 

