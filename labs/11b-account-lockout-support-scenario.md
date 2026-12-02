# Lab 11b – Account Lockout Support Scenario

## Objective

Handle an account lockout the way a support specialist would. Verify the caller's identity, confirm the lockout in Active Directory and the Security log, identify the source of the failed sign-ins, unlock the account, confirm the fix, and document the ticket. This lab builds on Lab 11, which configured the password and account lockout policies.

## Environment

- Domain: `corp.northstar.local`
- Domain Controller: `WIN-SRV-DC01`
- Client: `WIN-CLIENT01`
- Operating System: Windows Server 2022
- Test user: `alex.employee` (standard domain user in the `NorthStar Users` OU)
- Security group: `Clinic-FrontDesk`
- Policy from Lab 11: lockout after 10 invalid attempts, 15 minute lockout duration, 15 minute counter reset

## Scenario

A front desk employee at a small clinic calls the help desk. He cannot sign in, his account is locked, and patients are arriving. The goal is to verify who is calling, restore access quickly, find out why it happened, and document the work.

The lockout in this lab was simulated by entering incorrect passwords from `WIN-CLIENT01`. The call was a practice scenario, so the user's explanation of the cause was part of the exercise.

## 1. Prepared the Test User

Used a dedicated test account, `alex.employee`, for the scenario. Added details to the account that can be used for identity verification:

- Description: `Front Desk, Riverbend Family Clinic`
- Telephone number: a fictional number in the reserved 555-0100 range

Created a global security group named `Clinic-FrontDesk` and added `alex.employee` as a member through the group's Properties window.

[![Clinic-FrontDesk Members](../screenshots/lab-11b-clinic-frontdesk-members.jpg)](../screenshots/lab-11b-clinic-frontdesk-members.jpg)

Confirmed that the account could sign in at `WIN-CLIENT01` before starting the test.

## 2. Simulated the Lockout

On `WIN-CLIENT01`, selected **Other user** at the sign-in screen and entered `alex.employee` with an incorrect password 10 times within the 15 minute counter window. After the 10th attempt, Windows reported that the account was locked out.

This matches the threshold of 10 invalid attempts configured in Lab 11.

## 3. Took the Support Call

Handled the request in this order:

1. Greeted the caller and asked for his full name and username to find the account.
2. Acknowledged the urgency and asked him to verify two details: his department and the callback number on his account.
3. Compared both answers with the Description and Telephone fields on the account in Active Directory. Both matched, so identity was confirmed.
4. Told the caller what would happen next and how long it would take.

No changes were made to the account until identity was verified.

## 4. Confirmed the Lockout

On `WIN-SRV-DC01`, opened the account's Properties in Active Directory Users and Computers. The **Account** tab showed that the account was currently locked out, with the **Unlock account** option available.

[![Account Tab Showing Locked Account](../screenshots/lab-11b-03-account-tab-locked.jpg)](../screenshots/lab-11b-03-account-tab-locked.jpg)

Checked the account status in PowerShell:

```
Get-ADUser -Identity alex.employee -Properties LockedOut,BadPwdCount,LockoutTime |
Format-List SamAccountName,LockedOut,BadPwdCount,LockoutTime
```

The output showed `LockedOut` as `True` and `BadPwdCount` as `10`.

[![Get-ADUser Output Showing Locked Account](../screenshots/lab-11b-02-get-aduser-locked.jpg)](../screenshots/lab-11b-02-get-aduser-locked.jpg)

## 5. Investigated the Cause

Opened Event Viewer on `WIN-SRV-DC01`, went to the Security log, and filtered for Event ID `4740`. The event for `alex.employee` listed `WIN-CLIENT01` as the **Caller Computer Name**.

[![Event ID 4740 for alex.employee](../screenshots/lab-11b-04-event-4740.jpg)](../screenshots/lab-11b-04-event-4740.jpg)

The caller computer shows which device sent the bad passwords. In a real ticket, this helps narrow down causes such as an old password saved on a phone, a mapped drive, or another computer.

Asked the user whether anything had changed recently. In the scenario, he said he had changed his password the previous week and believed an old password was still saved on his phone.

## 6. Unlocked the Account

In Active Directory Users and Computers, opened the account's Properties, selected the **Account** tab, checked **Unlock account**, and clicked **Apply**, then **OK**.

[![Unlock Account Option Selected](../screenshots/lab-11b-05-unlock-account.jpg)](../screenshots/lab-11b-05-unlock-account.jpg)

## 7. Verified the Fix

Reopened the account's Properties after refreshing the console. The lockout message on the **Account** tab was gone, which confirmed the account was no longer locked.

[![Account Tab After Unlock](../screenshots/lab-11b-06-account-tab-unlocked.jpg)](../screenshots/lab-11b-06-account-tab-unlocked.jpg)

In the scenario, the user confirmed that he could sign in again.

## 8. Closed the Call

Told the user his account was unlocked and asked him to update the saved password on his phone. Advised him to call the help desk if the account locked again, instead of retrying the sign-in. Asked whether he needed anything else before ending the call.

## 9. Documented the Ticket

```
Ticket: User locked out, cannot sign in (Alex Employee)
Date: December 1, 2026
Requester: Alex Employee, front desk, Riverbend Family Clinic
Priority: High (patients arriving)
Identity verified: Yes. Confirmed department and callback number
against the account.
Findings: LockedOut = True, BadPwdCount = 10. Event 4740 shows
caller computer WIN-CLIENT01.
Likely cause: User reports he changed his password last week and
believes the old password is still saved on his phone.
Action: Unlocked the account.
Verification: LockedOut no longer shown on the Account tab. User
confirmed he could sign in.
Follow-up: Asked user to update the saved password on his phone.
Advised him to call the help desk if the account locks again.
Status: Resolved
```

## Sample Customer Reply

```
Hi Alex,

Your account was locked after several sign-in attempts with an older
password. I have unlocked it, and you should be able to sign in now.

Please update the saved password on your phone, since that is the most
likely source of the old password. If your account locks again, please
call us instead of trying again and we will take a look.

Thanks,
[Your name]
```

## Escalation Notes

Escalate to a senior specialist or security contact if:

- The lockouts keep returning after the user updates saved passwords
- The caller computer is unknown or the attempts come from an unexpected location
- The identity of the person asking cannot be verified
- The account belongs to an administrator or privileged user

Include the account name, the lockout times, the Event 4740 caller computer, and what has already been checked.

## Findings

- Identity should be verified before an account is unlocked. The caller's department and callback number were confirmed against the account before any changes were made.
- The lockout was visible in more than one place: the Account tab in Active Directory Users and Computers and Event ID 4740 in the Security log on the domain controller.
- Event 4740 identifies the Caller Computer Name, which helps find the source of repeated bad passwords.
- The lockout was simulated with 10 failed sign-ins from `WIN-CLIENT01`, matching the threshold configured in Lab 11.
- After the unlock, the lockout indicator on the Account tab was gone and the user could sign in again.
- Clear ticket notes let another team member understand what happened and what was done without contacting the user.
- Explaining the likely cause and how to prevent it helps reduce repeat tickets.

## Conclusion

Practiced handling an account lockout as a support request. Verified the caller's identity, confirmed the lockout in Active Directory and the Security log, identified the source computer from Event 4740, unlocked the account, confirmed the fix, and documented the ticket.

This lab connects the lockout policy configured in Lab 11 to the steps a support specialist follows when a user is locked out.
