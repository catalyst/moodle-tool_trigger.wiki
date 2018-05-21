This plugin provides a flexible system for Moodle administrators to set up external actions (such as an HTTP request or an email), in response to specified [Moodle events](https://docs.moodle.org/dev/Event_2).

# Workflows

To schedule an external action in response to Moodle event, you create a **workflow**. Each workflow is set to run in response a specified **trigger event** type (e.g. "Course Created", "User Logged in", etc.). The plugin then uses the Moodle Events API to listen for events of that type. When one occurs, the plugin adds a copy of the workflow and the event to its queue, and runs the workflow on the next cron execution.

Workflows consist of a series of **steps**, which are executed in order. There are three types of steps:

1. **Lookups** are steps which add data to the workflow task. For example, most events contain the userid of the user involved, but not their full data such as name, email, etc. The "user lookup" step reads the "userid" field of the event, looks up the user in the database, and adds the user's data to the workflow, for subsequent steps to make use of.

2. **Filters** are steps that can inspect the workflow's data and halt the further execution of the workflow task if some condition is not met. For example, you may only want to carry out the workflow's actions when a specific user logs in, so you could use a filter step to check for that user's username, and to halt the workflow for any other user.

3. **Actions** are steps that have some external effect, such as sending an email or making an HTTP POST request. These should typically be the last step in a workflow.

## Datafields & message templates
Steps communicate data to each other through **datafields**, which are a combination of the data from the initial event, and data added by lookup steps. Datafields serve two purposes:

1. They provide a way for a workflow author to specify a particular piece of data to use in a step. For example, in the user lookup step, the workflow author must specify which field to get the user ID from. This might be "userid", "relateduserid", "other_teacherid", etc.

2. An action step's configuration may include `{placeholders}`, to put the values of datafields into an outgoing message. For example, an HTTP POST action may need the target URL to vary like so: `http://example.org/api?username={user_username}`. Or an email action may want to include details like `{user_fullname} logged into {course_shortname}.`.

Datafields come from these sources:

1. The [standard event fields](https://docs.moodle.org/dev/Event_2#Properties)

2. The event's "other" field, if it has one. These elements will have their name prefixed with "other", e.g. "other_courseshortname"

3. Data added by lookup steps. A lookup step will usually allow the workflow author to specify a prefix for the added data fields. For example, the user lookup step defaults to the prefix "user_", and will add fields such as "user_firstname", "user_lastname", "user_email", etc.

(Because the events are serialized into a table and then restored at the next cron run, the workflow does not have access to non-serialized event data, such as [record snapshots](https://docs.moodle.org/dev/Event_2#Record_caching). However, this data can usually be added by a lookup step.)

# Create a new Workflow
## Describe Workflow and choose event to monitor.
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
> param1={user_email}&param2={user_firstname}

and the users email and firstname would be passed to the external url with the names "param1" and "param2"

## Event Processing.
This plugin relies on a scheduled task to process events. You must have cron running on your site - Moodle recommends that cron is run every minute - see: https://docs.moodle.org/en/Cron

If using Moodle 3.3 and higher you can trigger tasks manually, as an admin go to _Site administration > Server > 
Scheduled tasks_ and you will see 2 tasks for the tool_trigger plugin.
* \tool_trigger\task\cleanup - this is responsible for deleting information about processed events (configurable by the admin - set to 24 hours by default.) - by default this task is set to run daily.
* \tool_trigger\task\process_workflows - this task is responsible for checking to see if any events are in the queue for processing. This is set to run every minute (as long as your overall cron process runs at least every minute)
 

