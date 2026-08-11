
**Alert Management Platforms**

|Solution|Examples|Description|
|---|---|---|
|SIEM  <br>System|Splunk ES,   <br>Elastic|SIEM have solid alert management capabilities and are a perfect choice for most SOC teams|
|EDR or  <br>NDR|MS Defender,  <br>CrowdStrike|While EDR and NDR provide their own alert dashboards, it is preferred to use SIEM or SOAR|
|SOAR  <br>System|Splunk SOAR,  <br>Cortex SOAR|Bigger SOC teams can use SOAR to aggregate and centralise alerts from multiple solutions|
|ITSM  <br>System|Jira,  <br>TheHive|Some teams may have a custom ticket management (ITSM) setup using a dedicated solution  <br>(The GIF above is taken from Trello, a simple tool that can be adapted to ITSM needs)|

## Alert Properties

| №     | Property          | Description                                                                                                                | Examples                                                                                                                         |
| ----- | ----------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **1** | Alert Time        | Shows alert creation time. Alert usually triggers  <br>                                                                    | - Alert Time: March 21, 15:35                                                                                                    |
| **2** | Alert Name        | Provides a summary of what happened,  <br>based on the detection rule's name                                               | - Unusual Login Location<br>- Windows RDP Bruteforce                                                                             |
| **3** | Alert Severity    | Defines the urgency of the alert,  <br>initially set by detection engineers,  <br>but can be altered by analysts if needed | - (🟢) Low / Informational<br>- (🟠) High / Severe<br>- (🔴) Critical / Urgent                                                   |
| **4** | Alert Status      | Informs if somebody is working on the alert  <br>or if the triage is done                                                  | - (🆕) New / Unassigned<br>- (🔄) In Progress / Pending<br>- (✅) Closed / Resolved                                               |
| **5** | Alert Verdict     | Also called alert classification,  <br>explains if the alert is a real threat or noise                                     | - (🔴) True Positive / Real Threat<br>- (🟢) False Positive / No Threat                                                          |
| **6** | Alert Assignee    | Shows the analyst that was assigned  <br>or assigned themselves to review the alert                                        | - Assignee can sometimes be called alert owner<br>- Assignee takes responsibility for their alerts                               |
| **7** | Alert Description | Explains what the alert is about,  <br>usually in three sections on the right                                              | - The logic of the alert generating rule<br>- Why this activity can indicate an attack<br>- Optionally, how to triage this alert |
| **8** | Alert Fields      | Provides SOC analysts' comments  <br>and values on which the alert was triggered                                           | - Affected Hostname<br>- Entered Commandline<br>- And many more, depending on the alert                                          |
 **Alert Triage**
![[Pasted image 20260116141316.png]]
## Investigation
1. Understand who is under threat, like the affected user, hostname, cloud, network, or website
2. Note the action described in the alert, like whether it was a suspicious login, malware, or phishing
3. Review surrounding events, looking for suspicious actions shortly after or before the alert
4. Use threat intelligence platforms or other available resources to verify your thoughts

