# About this guide
In 2017, Jamf released an integration with Microsoft Endpoint Manager’s (formerly Intune) Partner Device Management (PDM) API. This API allows Jamf Pro to send [inventory data](https://docs.jamf.com/technical-papers/jamf-pro/microsoft-intune/10.34.0/Appendix__Inventory_Information_Shared_with_Microsoft_Intune.html) for managed computers to Microsoft Endpoint Manager, where compliance is then calculated using [Microsoft Endpoint Manager’s Compliance Policies](https://docs.microsoft.com/en-us/mem/intune/protect/compliance-policy-create-mac-os).

 

In order for Jamf Pro to send data to Microsoft Endpoint Manager, computers must be registered to Azure AD using Company Portal, and a jamf agent (jamfAAD) must collect and maintain an active user session token. Organizations seeking to use the PDM integration must guide end users through this registration flow. 

 

The following document addresses best practices for registration, including configuration of the jamfAAD agent, Azure AD SSO Extension, using policies to guide the user, and tracking registrations via Extension Attributes.


***

## Configuring the JamfAAD agent
### UseWKWebView
JamfAAD must prompt the user to sign in with their Azure AD credentials in order to obtain a user session token. To do this, JamfAAD leverages [MSAL](https://docs.microsoft.com/en-us/azure/active-directory/develop/msal-overview), and defaults to MSAL’s ASWebAuthenticationSessionRequest. ASWebAuthenticationSessionRequest calls on the user’s default browser (if that browser supports ASWebAuth) to handle a sign in to [login.microsoft.com](http://login.microsoft.com/)

However, due to the variability introduced by supporting multiple browsers (ASWebAuth is supported by Chrome, Edge, and Safari), the default browser can often be a point of failure for conditional access registrations. 

 

In [Jamf Pro 10.38 and higher](https://docs.jamf.com/technical-articles/Troubleshooting_Microsoft_Azure_Login_Using_JamfAAD.html), an optional configuration was added to use MSAL’s WKWebView instead. This leverages macOS’s built in WebView to present the Azure AD login. **This setting is recommended to all environments that are compatible with WKWebView** (note some forms of MFA, like hardware tokens, are not supported by WKWebView at time of writing).

To use UseWKWebView, [push this PLIST out to the com.jamf.management.jamfAAD preference domain.](https://github.com/benwhitis/Jamf_Conditional_Access/blob/main/useWKWebView.plist)

![Screen shot of UseWKWebView configured](https://user-images.githubusercontent.com/51002118/184687932-de202faf-95f4-4a3f-89cb-76cd8016b6ae.png)
![UseWKWebView Configuration in Jamf Pro](https://user-images.githubusercontent.com/51002118/184688405-86b9cfdc-02b0-4e31-a957-501dcc288b5b.png) 


### Retry Logic
Note: The retry logic configuration is no longer needed, as Jamf Conditional Access.app no longer runs a recurring gatherAADInfo (as of Jamf Pro 11.5). Retry logic only applied to the recurring gatherAADInfo, so it no longer serves a purpose.

I have removed the content of this section but will leave this text in place for those looking for information on the retry logic

***

## Azure AD SSO Extensions

In MacOS 10.15, Apple rolled out their first iteration of SSO extensions. Microsoft has published their SSO extension, which uses Microsoft Company Portal on macOS, and Microsoft Authenticator on iOS. The SSO extension can handle authentication for any app that uses MSAL, or that supports redirect SSO extensions. Since JamfAAD uses MSAL, this means that the SSO extension can handle the JamfAAD sign in prompts automatically. This reduces the registration flow to a single authentication in Company Portal, and is recommended for all environments. 

_Note: The SSO extension does not bypass MFA, if the jamfAAD sign in falls into a Conditional Access policy requiring MFA, the user will be prompted to sign in and complete MFA_

Microsoft has published documentation on how to configure the Azure AD SSO extension in Jamf Pro here: [Microsoft Enterprise SSO plug-in in Jamf Pro](https://docs.microsoft.com/en-us/mem/intune/configuration/use-enterprise-sso-plug-in-ios-ipados-macos-with-jamf-pro)

In order to grant jamfAAD access to the SSO extension, com.jamf.management. must be added to the AppPrefixAllowList (step 5 in the Microsoft document). [Here's an example plist.](https://github.com/benwhitis/Jamf_Conditional_Access/blob/main/SSOeAllowJamfAAD) 

![Custom settings configured in Jamf Pro's SSO Extensions payload](https://user-images.githubusercontent.com/51002118/184689760-475c19df-1be8-4110-b7da-2fc7378e3448.png)


***

## Prompting Users to Register
To initiate the registration, the user must run the registration policy from Self Service. A policy that leverages osascript, JamfHelper, SwiftDialog, or other user notification tools can guide the user to execute the policy and provide some explanation of what is happening and why.

[Here's a link to a script that leverages SwiftDialog to prompt the user to register from Self Service.](https://github.com/benwhitis/Jamf_Conditional_Access/blob/main/User%20Registration%20Prompt.zsh)

![Screenshot of registration prompt](https://github.com/benwhitis/Jamf_Conditional_Access/assets/51002118/17b760bc-2068-4e05-9df6-0fb595c2a344)



***

## Tracking Registration
After users register, there are two things to look for on the computer itself to gauge whether or not the registration was successful: 
* Is there a Workplace Join key in the user’s Login Keychain

* Was jamfAAD able to obtain the Azure AD ID of the user

[Here's a link to an extension attribute that checks both.](https://github.com/benwhitis/Jamf_Conditional_Access/blob/main/EA_registrationStatus)

### The script can return one of four results: 

1. **Registered**

This signifies that the user has a WPJ certificate in their keychain, and jamfAAD has successfully obtained their Azure AD ID.


2. **WPJ Key present, JamfAAD PLIST missing**

This signifies that the user has a WPJ certificate in their keychain, but jamfAAD has never run. This may indicate that the user was manually registered via Company Portal without jamfAAD calling the registration. 

Machines in this state should run the registration policy in Self Service. 


3. **WPJ Key present, AAD ID not acquired**

This signifies that the user has a WPJ certificate in their keychain, but jamfAAD has not successfully obtained the Azure AD ID of the user. JamfAAD may try again to grab the AAD ID of the user within the next two hours. 

This scenario may also be remediated by running `/Library/Application\ Support/JAMF/Jamf.app/Contents/MacOS/Jamf\ Conditional\ Access.app/Contents/MacOS/Jamf\ Conditional\ Access gatherAADInfo` on that machine as the logged in user. 

_Note: If this command is run as root, it will do more harm than good. If running from Jamf Pro, make sure to run it as the logged in user!_


4. **Not Registered**

This indicates that no WPJ certificate is present in the user’s login keychain. This indicates that either the machine has never been registered via Company Portal, or something has happened to the user’s login keychain. If the machine was previously registered, this may indicate a password reset was performed (password resets will most often result in the loss the existing login keychain). 

Machines in this state should run the registration policy from Self Service.

![Jamf Pro computer smart group using the extension attribute's results to identify registered computers](https://user-images.githubusercontent.com/51002118/184691258-392c8da5-0665-44fb-adc7-bb0a99d82f90.png)

