# Foundry Sample with Collections

This sample is designed to show how to use collections in Falcon Foundry. It contains a few capabilities:

1. Collections:

   - [**event_logs**](collections/event_logs.json)
   - [**processing_checkpoints**](collections/processing_checkpoints.json)
   - [**security_events_csv**](collections/security_events_csv.json)
   - [**threat_intel**](collections/threat_intel.json)
   - [**user_preferences**](collections/user_preferences.json)

2. Python functions:

   - [**csv-import**](functions/csv-import/main.py): Shows how to import CSV files and convert to collection data
   - [**log-event**](functions/log-event/main.py): Uses FalconPy to store data in a collection
   - [**process-events**](functions/process-events/main.py): Processes events with checkpointing to prevent
     duplicates

3. Test workflows to invoke the last two functions.
4. Extensive integration testing for the CSV import via GitHub Actions.
5. UI extensions on **Host setup and management** > **Host management** that can be used to do CRUD (Create, Read, Update, and Delete) on the `user_preferences` collection.

   ![The User Preferences extension in a host's details panel, with theme, dashboard layout, and notification settings stored in the user_preferences collection](collections-toolkit-user-preferences.png)

## Prerequisites

- **Subscriptions**: Falcon Foundry, Falcon Insight, Falcon Next-Gen SIEM, or Charlotte Agentic SOAR lets you [install Falcon Foundry apps](https://docs.crowdstrike.com/access?ft:originId=y3b1305d). The base [execution entitlement tier](https://docs.crowdstrike.com/access?ft:originId=oe5fed33) includes 10,000 action executions a month, and each test workflow run uses some of them.
- **Scopes**: The app requests no API scopes. Its functions, workflows, and UI extensions only read and write the app's own collections.
- **Roles**: App User, App Developer, or Falcon Administrator can install the app. The app also defines a `threat-intel-access` role. Only users with that role can access the `threat_intel` collection. Falcon Foundry assigns new app roles to all Falcon Administrators, and an administrator can assign it to other users. Everything else in the app is open to anyone in your CID once it's installed.

## Usage

After installing the app, go to **Fusion SOAR** > **Workflows** to see the test workflows for functions. Execute the **Test log_event_handler function** workflow to ensure it works. You can also run the **Test process_events_handler function** to verify its functionality. The **Test user_preferences collection** workflow shows how you can use built-in Fusion SOAR actions to CRUD a collection. The **Test threat_intel collection** workflow does the same for `threat_intel`, which only users with the `threat-intel-access` role can access.

To test with larger datasets, you can generate and import 250 security events using the provided scripts. Navigate to the `functions` directory and run `python generate_security_events.py` to create a CSV file with sample security events. Then use the `csv-import` function with the `import-large-events.sh` script to import the data into your collection.

```shell
cd foundry-sample-collections-toolkit/functions

# Generate a bunch of events in a CSV file
python generate_security_events.py

# Set env variables; app must be deployed for ID
cd csv-import
export APP_ID=...

# Make sure your API client has CustomStorage scope
export FALCON_CLIENT_ID=... 
export FALCON_CLIENT_SECRET=...

# Run function
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt --upgrade pip
python main.py

# Open a new terminal, and navigate to the functions directory 
# Import the CSV file to your collection
sh import-large-events.sh
``` 

To see the UI extensions, go to **Host setup and management** > **Host management** and click on a host. Look for the **User Preferences** panel on the right. Click to expand, save your preferences, and click the **Save Preferences** button. Refresh your browser to confirm your preferences are saved. Use the 🗑️ icon to delete your preferences. 

There's also a **Collections CRUD** UI extension that shows how to CRUD a collection with foundry-js. 

The source code for this app can be found on GitHub: <https://github.com/CrowdStrike/foundry-sample-collections-toolkit>. 
