# Introduction
Microsoft recently (week of March 18) released a new version of Company Portal (v5.2401.2) that enabled Platform SSO features. While this feature is still in Preview, many environments have begun testing Platform SSO with Jamf Conditional Access workflows. This blog describes what kind of behavior we can expect today, and how things will change shape in the future.

# Warning: Platform SSO is in preview
It is *strongly discouraged* to use Microsoft's Platform SSO in production right now. This document is intended to help administrators understand what the expected behavior is today, and how things will look moving forward. This document is intended to assist with *testing scenarios only*.

## What happens when a user signs in to Microsoft Platform SSO?
The local macOS user account password is synced with Entra ID

* If the machine was registered via the Jamf Pro Device Compliance or Conditional Access integration:

  * The Workplace Join key is removed from the user’s login keychain

  * The existing “Microsoft Entra registered” computer record in Entra ID is deleted

* A new “Microsoft Entra joined” computer record is created in Entra ID

  * This new record will have a compliance status of “N/A” until compliance data is sent through the Jamf Pro integration

## Achieving Compliance Status after signing in to Platform SSO
As mentioned above, when a user signs in to Platform SSO, any existing computer record in Entra ID is deleted, and a new computer record is created. This new computer record will not be in a “Compliant” state until Jamf Pro sends compliance data to the new computer ID.

### GatherAADInfo
JamfAAD has a recurring silent authentication, referred to as gatherAADInfo, that performs a user authentication against Entra ID to collect the user and device ID’s and then sends them to Jamf Pro. All we need to do to send compliance data against the new record is to either wait for a recurring gatherAADInfo to run (once every two hours unless the computer is deactivated), or call it as the logged in user like this:

`/Library/Application\ Support/JAMF/Jamf.app/Contents/MacOS/Jamf\ Conditional\ Access.app/Contents/MacOS/Jamf\ Conditional\ Access gatherAADInfo`

Heads up, if this command is being run via a Policy either in Self Service or recurring check-in, it needs to be run as the logged in user:

`loggedInUser=$( /usr/sbin/scutil <<< "show State:/Users/ConsoleUser" | /usr/bin/awk '/Name :/ && ! /loginwindow/ { print $3 }' )
su -l $loggedInUser -c "/Library/Application\ Support/JAMF/Jamf.app/Contents/MacOS/Jamf\ Conditional\ Access.app/Contents/MacOS/Jamf\ Conditional\ Access gatherAADInfo"`
 

After a gatherAADInfo completes, Jamf Pro will send compliance data to the new record in Entra ID, marking it compliant/non-compliant (depending on smart group membership in Jamf Pro).

 
# Challenges, and what’s next
Right now, there is a gap in timing between when the user signs in to Platform SSO, and when Jamf Pro sends compliance updates for the new Device record in Entra ID. Because users will not be able to meet Device Compliance requirements during this time, it is important to make that gap as short as possible. 

In an upcoming version of Jamf Pro, logic will be in place to detect when the user signs in to Platform SSO, and the chain of events to send compliance data will immediately kick off. 

Until then, organizations eager to test Platform SSO with device compliance will need to either wait for the recurring gatherAADInfo to run, or set up a policy to run a gatherAADInfo from Self Service after signing in to Platform SSO.