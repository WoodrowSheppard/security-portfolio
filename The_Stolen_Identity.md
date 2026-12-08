
# ["Investigating a policy compliance break in Azure"]

## Scenario
An attacker stole the credentials of an employee to gain a foothold in an Azure subscription. They then proceeded to register an app.

## Environment
Live multi-user Azure training tenant, Reader access. 

## Investigation
1: I navigated to the app the suspicious new app that was created. I then went to the branding and properties tab to see who made it. It turns out that it was an employee with antiquated permissions in a legacy app.
<img width="1919" height="1089" alt="image" src="https://github.com/user-attachments/assets/241655d9-b79d-4e40-ad53-c10df5d110ea" />
2: While investigating certificates and secrets tab for more information, I found a client secret with an expiration date set to 12/31/2099, no doubt a method to maintain a foothold. 
<img width="1918" height="1087" alt="image" src="https://github.com/user-attachments/assets/bb6945f9-4e1f-47bb-8a57-c9873ac92483" />
3: After investigating the owners tab, I found that this app has another app created under it. With this app, the intruder can rely on more than just the client secret as a means of keeping their foothold.
<img width="1918" height="1091" alt="image" src="https://github.com/user-attachments/assets/2d1ccc0e-8b08-42f3-8218-b9736e2a8a82" />
<img width="1918" height="1089" alt="SI_3" src="https://github.com/user-attachments/assets/ebbf69c0-5c1d-49b0-9ec8-b9240dc341df" />
4: While investigating under the expose an API tab, I found a custom scope the intruder placed as an extra layer of protection against the removal of their client secret.
<img width="1921" height="1097" alt="image" src="https://github.com/user-attachments/assets/805a16f6-f691-4271-810a-ca9534b4e611" />
5: Now that I've established that the intruder has a protected foothold and an app under his control, it's time to explore what they seek to gain from this. 
While exploring the authentication tab, it is revealed that the intruder means to gather tokens from users via sign in response token being redirected to the intruder.  

<img width="1926" height="1087" alt="image" src="https://github.com/user-attachments/assets/56d47564-967a-48c4-bf02-4f2794ae4dd4" />

<img width="532" height="726" alt="image" src="https://github.com/user-attachments/assets/eca67cda-06c7-4166-bacc-8d1f3712292e" />







## What broke / what surprised me
What initially surprised me was the layer of the environment that the non compliant policy was found in. I would have that that this vulnerability would appear somewhere in the security tab on the subscription layer. in retrospect, it makes since that the alert would appear in the policy section of the environment itself if it triggered an audit compliancy break. 

## Findings and recommendations
I found that the problem is that the policy that is in charge of upholding the strict naming conventions of this subscription was set to audit. I would recommend setting the effect type of this policy to deny, since there should be no reason to allow a resource in this subscription to defy the naming policy.

## What I learned
I learned:
- How to gather information about policy breaks from multiple parts of the Azure blade.
- The need to make sure every policy is set to the correct effect type.
- When to check the security of a subscription vs when to check for policy compliance breaks.
