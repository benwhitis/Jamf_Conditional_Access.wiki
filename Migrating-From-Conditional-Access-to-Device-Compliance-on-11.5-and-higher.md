# UPDATE - GCC High now supported
Jamf Pro 11.7.1 supports device compliance migration for Microsoft GCC High environments. Organizations using GCC High must modify the script before deploying. Please replace the client ID on line 18 with this value: `dcf07df3-346f-4f0e-b803-c1f0ea0fb5ae`

# Overview
The migration from Jamf Pro's Conditional Access integration to the new Device Compliance integration requires each registered computer to successfully complete a `gatherAADInfo` in order to send data across the new connection. Prior to Jamf Pro 11.5, a recurring `gatherAADInfo` ran every 2 hours. This was removed in 11.5 due to some [undesired consequences of running this recurring authentication](https://github.com/benwhitis/Jamf_Conditional_Access/wiki/Jamf-Conditional-Access-Prompts-and-Troubleshooting-Deactivation). 

On Jamf Pro 11.5 and higher, this `gatherAADInfo` still needs to complete, but must be called via script or command line. In addition, the command must be run while the user is logged in, as there may be a prompt for the user to sign in.

## Script details
[The script linked here](https://github.com/benwhitis/Jamf_Conditional_Access/blob/main/DeviceComplianceMigrator.sh) is intended to simplify this migration process by enabling a script that will run a `gatherAADInfo` as the logged in user via a LaunchAgent. The LaunchAgent will run immediately if the user is logged in. If the user is not logged in, the script will run the next time the user logs in. Afterward, the LaunchAgent is deleted automatically.

This script also forces a jamf management framework update to ensure the computer is ready for migration before the gatherAADInfo runs.

Unlike the official documentation, where the script must be run via Self Service, this script can be run on recurring check-in.

In detail, the script does the following: 
1. Validates that the jamf management framework is up to date and ready for migration (`jamf manage`)
2. Creates a script in `/Users/$USER/Library/JamfAADStaging`
3. Creates a LaunchAgent in `/Users/$USER/Library/LaunchAgents` to run the script from step 2 if the user is logged in, or the next time the user logs in.
4. The script in step 2 runs a gatherAADInfo to complete the migration, then deletes the LaunchAgent and the script. The LaunchAgent will be unloaded the next time the user logs out or reboots.

Link to script: [https://github.com/benwhitis/Jamf_Conditional_Access/blob/main/DeviceComplianceMigrator.sh](https://github.com/benwhitis/Jamf_Conditional_Access/blob/main/DeviceComplianceMigrator.sh)

## Pre-requisites 
### Managed Login Item
Because this script creates a LaunchAgent, by default the user will receive a notification that a login item has been added. This can be silenced by deploying a managed login items configuration profile to allow the LaunchAgent by its label, `com.jamf.management.jamfAAD.migrator.plist`. [Link to a configuration profile here](https://github.com/benwhitis/Jamf_Conditional_Access/blob/main/Managed%20Login%20Items%20-%20Jamf%20Device%20Compliance%20Migration.mobileconfig). (Download, save as .mobileconfig, upload to Jamf Pro, deploy to computers)

This profile can be deployed before the rest of the migration flow runs. It pre-approves the LaunchAgent so the user does not receive a notification when the LaunchAgent is created.

### Enable the Device Compliance integration
Do not deploy this script until the migration flow on the Jamf Pro server has been completed. [Follow the official documentation](https://learn.jamf.com/en-US/bundle/technical-paper-microsoft-intune-current/page/Migrating_from_macOS_Conditional_Access_to_macOS_Device_Compliance.html), but substitute this script for the script in the doc. 

Note: When setting up the Applicable group in Jamf Pro, make sure all computers that will migrate (and all computers that will register with the new integration) fall into the Applicable group. Failure to properly define the applicable group will stop computers from migrating properly. 

Note: This script can run on recurring check-in, rather than the user executing the script from Self Service.

## Monitoring progress 
Because this script hands off the gatherAADInfo to a LaunchAgent rather than running it directly, the policy logs will not indicate when the computer has successfully migrated. To monitor progress, use the built-in Jamf Pro Smart Group criteria `Device Compliance Integration - Registration Status   - is -  Registered`. Computers will fall into this smart group when the gatherAADInfo runs and sends a signal back to the Jamf Pro server. Membership in this smartgroup also indicates that Jamf Pro has sent compliance data through the new Device Compliance connection to Entra ID.
