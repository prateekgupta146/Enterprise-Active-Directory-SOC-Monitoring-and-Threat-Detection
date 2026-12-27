# Failed Logon Activity – Detection Scenario

## Objective
Document a controlled authentication-failure scenario and outline how a SOC analyst can identify repeated failed logon activity in an authorized Active Directory lab.

## Scenario
A designated lab user account experiences multiple unsuccessful sign-in attempts. The investigation focuses on identifying the affected account, reviewing the source of the attempts, establishing the activity timeline, and determining whether the pattern requires further investigation.

## Detection focus
- Repeated failed logon events
- Accounts receiving repeated authentication failures
- Source workstation or IP address, where available
- Authentication protocol and logon type
- Potential account-lockout activity
- Successful authentication following repeated failures

## Relevant Windows Event IDs
| Event ID | Description |
|---|---|
| 4625 | An account failed to log on |
| 4771 | Kerberos pre-authentication failed |
| 4776 | NTLM credential validation |
| 4740 | A user account was locked out |

Event availability depends on the authentication method, audit policy, and the system generating the event.

## Investigation approach
1. Identify the failed authentication events.
2. Group events by account and source.
3. Review timestamps and frequency.
4. Check whether the account later authenticated successfully.
5. Review account-lockout events and related activity.
6. Document findings and recommend appropriate action.

## Scope and safety
This scenario is intended only for an isolated, authorized lab environment using a designated test account. Avoid repeated attempts that could lock out accounts or disrupt services.

## Project status
This document describes a planned detection scenario. It does not, by itself, establish that the simulation was executed or that alerts were generated.
