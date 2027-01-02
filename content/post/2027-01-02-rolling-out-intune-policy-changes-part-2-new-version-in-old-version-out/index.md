---
title: "Rolling Out Intune Policy Changes, Part 2: New Version In, Old Version Out"
author: Sander Rozemuller
description: "An Intune deployment brings the new version of a policy in, but it leaves the old one where it is. What I tested to get the old version out, and how the audit log tells you what to exclude."
url: "/rolling-out-intune-policy-changes-part-2-new-version-in-old-version-out/"
images:
  - "images/post/rolling-out-intune-policy-changes-part-2-new-version-in-old-version-out/image.png"
categories:
  - Microsoft Intune
  - Automation
date: 2027-01-02T10:00:00+01:00
tags:
  - Intune Deployments
  - Deployment Rings
  - Change Management
  - Graph API
  - PowerShell
  - Audit Logs
---

In [part 1](/rolling-out-intune-policy-changes-part-1-the-process/) I described the process: never edit the production policy, make a new version next to it, and bring that version to your users ring by ring. Intune Deployments can do the ring by ring part for you.

There is one thing a deployment doesn't do. It adds groups to the new version, but it leaves the old version alone. So after Ring1 starts, the users in Ring1 have v001 and v002. This post is about getting v001 out.

I first tried it with a second deployment. That didn't work, and I show what I tested and where it stopped. After that I show the idea that does work, with a small PowerShell script as an example. Deployments are still in public preview, so check the behaviour in your own tenant first.

This post is part of a series about rolling out Intune policy changes with Deployments:

1. [The process, and what Deployments do](/rolling-out-intune-policy-changes-part-1-the-process/)
2. **New version in, old version out** (this post)
3. From the portal to Graph
4. Automating the release

{{< toc >}}

## Why the old version has to go

Let's take the firewall policy from part 1. Firewall v001 is assigned to All users. Firewall v002 has one changed setting and gets Ring1.

A user in Ring1 is also in All users, so both policies land on the same device. Most settings are the same in both versions. The changed setting has two different values, and Intune reports that as a conflict. Don't expect the newest policy to win.

In short: a ring is only done when the new version is in and the old version is out.

## Exclude the ring, keep the assignment

The old version is assigned to All users, so you can't remove Ring1 from it. What you can do is add Ring1 as an excluded group. For every ring you add one more exclude:

| Moment | Firewall v002 (new) | Firewall v001 (old) |
| --- | --- | --- |
| Before the release | Not assigned | All users |
| Ring1 | Include Ring1 | All users, exclude Ring1 |
| Ring2 | Include Ring1 and Ring2 | All users, exclude Ring1 and Ring2 |
| Last ring | All users | All users, exclude Ring1, Ring2 and Ring3 |

Your fixed exceptions stay excluded from both versions the whole time.

Three things to check before you start:

1. Use the same type of group. Excluding a user group from a user assignment is supported, and so is a device group from a device assignment. Mixing them is not. If your rings are user groups, the old version must be assigned to users as well.
2. Be careful with dynamic device groups. Microsoft advises against using them as excluded groups, because the membership can be too late.
3. Ring3 must really contain everyone. A user who is in All users but not in Ring3 gets the new version in the last ring and never loses the old one.

### Your own group instead of All users

I use All users in this post to keep the example simple. In practice I normally use my own group. Not every resource type supports All users yet, and that group is often the one the licenses are assigned to. All users is also really everyone: [every user with an Intune license](https://learn.microsoft.com/en-us/intune/fundamentals/tenant-administration/add-groups), so admins and service accounts with a license get the policy too.

The result is the same. My own group contains everyone, so in the last ring it takes the place of All users. You only see a difference in the assignments of v002: [a normal group is added](https://learn.microsoft.com/en-us/intune/device-management/deployments/overview) and doesn't replace the earlier rings, so Ring1 and Ring2 stay in the list. That does no harm, because those users are in your own group too.

On the old version [an exclude wins from an include](https://learn.microsoft.com/en-us/intune/app-management/deployment/configure-assignment-scope), as long as both are user groups or both are device groups. So a ring that is excluded from v001 no longer gets it, also when your own group is still included. In the last ring you take your own group out of the included groups of v001.

## First in, then out

I add the new version first and take the old one out after that. For a short time the device has both versions, so you can see a conflict in that time. The other order gives you a moment without any version.

That moment can hurt. What happens to a setting when a policy is no longer assigned depends on the CSP behind it. Some settings keep their value and others don't. For a firewall policy I don't want to find that out in production.

You can also turn it around: take the old version out first and push the new one after that. Then there is no conflict, but the device can lose the whole policy for a while, including the settings that didn't change. With the new version first, only the changed setting is in conflict.

How long that gap is depends on the device. After a change Intune sends a push to devices that are online, and [the policy usually follows within minutes](https://patchmypc.com/blog/intune-policy-delivery-debugging-the-8-hour-sync-myth/). Microsoft is more careful and says [that can take up to a few hours](https://learn.microsoft.com/en-us/intune/device-configuration/troubleshoot-device-profiles). A device that is offline gets the change at its next sync. The 8-hour sync is the safety net, not the normal waiting time. So I keep the new version first. The other order only makes sense when a conflict on that one setting is worse than a period without the policy.

## What I tried first: an OUT deployment

My first idea was a second deployment. The IN deployment adds Ring1 to v002, and an OUT deployment excludes Ring1 from v001 an hour later. The same for Ring2 and Ring3. Intune would then do all the work.

I tested it and it doesn't work. The reason is simple: you can only schedule the groups you add, not the groups you exclude.

### Excluded groups count for the whole plan

A deployment treats the two kinds of groups differently:

| Group | When it goes on the policy |
| --- | --- |
| Included | Per ring, at the start time of that ring |
| Excluded | Right away, for the whole plan |

Microsoft describes it as well: [excluded groups apply to all rings](https://learn.microsoft.com/en-us/intune/device-management/deployments/overview). You can't make a ring that only excludes.

For v001 that is exactly wrong. Ring2 and Ring3 lose the old version together with Ring1, days before they get the new one.

I also looked for a way around it. These are the things I tested.

### A plan needs a ring

I started in the portal, with a plan that has only an excluded group and no ring. Intune doesn't save it:

```text
Property:Rings, Errors:Count is not >= 1 and <= 10., Exception:
```

So a plan needs between 1 and 10 rings, and the portal doesn't count an excluded group as a ring.

### A wait time doesn't help

In the JSON of a plan an excluded group looks like a ring, with a wait time. This is the plan I used, with a wait time of one day:

```json
{
  "displayName": "Exclude ring 2",
  "roleScopeTagIds": ["0"],
  "allowedAssignmentFilterPlatform": "windows10AndLater",
  "ringTemplates": [
    {
      "displayName": "Excluded groups",
      "activationCriteria": {
        "@odata.type": "#microsoft.graph.deviceAndAppManagementRingActivationDurationCriteria",
        "duration": "P1DT0H0M"
      },
      "assignmentConfigurations": [
        {
          "operation": "Add",
          "target": {
            "@odata.type": "#microsoft.graph.exclusionGroupAssignmentTarget",
            "groupId": "<id of Ring2>"
          }
        }
      ]
    }
  ]
}
```

It looks like something you can schedule, but the exclude still counts for the whole plan. The portal doesn't have a field for this wait time either.

### One deployment per policy

A separate deployment for every ring isn't a way out either. The second one on the same policy gives this error:

```text
Cannot create deployment because an active deployment already exists for PayloadId '<id of the policy>'. Existing deployment ID: '<id of the deployment>', State: 'NotStarted'. Only one active deployment is allowed per payload.
```

Look at the state. The first deployment hadn't even started and it already blocks the second one.

So I use a deployment to bring the new version in, and a script to take the old one out. Deployments are still in preview, so this can change.

## What does work: follow the audit log

Now there is only one deployment, the one that brings v002 in. Every time a ring starts, you exclude that ring from v001. If a ring doesn't start, there is nothing in the audit log and the old version stays where it is.

The idea has three steps:

1. Look in the audit log for a group that a deployment added to a policy.
2. Look for policies with the same name and a lower version.
3. Exclude the group from those older versions.

When a ring starts, Intune writes an event to the audit log. This is the part you need:

```json
{
  "activityType": "Create DeviceManagementConfigurationPolicyAssignment",
  "resources": [
    {
      "displayName": "Firewall v002",
      "type": "DeviceManagementConfigurationPolicy"
    },
    {
      "type": "DeviceManagementConfigurationPolicyAssignment",
      "modifiedProperties": [
        { "displayName": "Target.Type", "newValue": "GroupAssignmentTarget" },
        { "displayName": "Target.GroupId", "newValue": "<id of Ring1>" },
        { "displayName": "source", "newValue": "Deployment" }
      ]
    }
  ]
}
```

The event gives you the policy and the group. The name does the rest: Firewall v002 got a new group, so Firewall v001 is the one to look at. This only works when your policies have a fixed name with the version at the end.

### An example script

This script shows the three steps. It's an example to explain the idea, not a finished tool.

```powershell
# Example to show the idea, not a finished tool. Try it on a test policy first.
$graph = "https://graph.microsoft.com/beta/deviceManagement"
$since = (Get-Date).ToUniversalTime().AddDays(-1).ToString("yyyy-MM-ddTHH:mm:ssZ")
$nameAndVersion = '^(?<name>.+)\s+v(?<version>\d+(\.\d+)?)$'

# 1. The audit log: which group did a deployment add to which policy?
$events = (Invoke-MgGraphRequest -Uri "$graph/auditEvents?`$filter=activityDateTime ge $since" -OutputType PSObject).value |
    Where-Object { $_.activityType -eq "Create DeviceManagementConfigurationPolicyAssignment" }

# 2. The name: which policies have the same name and a lower version?
$policies = (Invoke-MgGraphRequest -Uri "$graph/configurationPolicies?`$select=id,name" -OutputType PSObject).value
$proposal = foreach ($event in $events) {
    $new = $event.resources | Where-Object { $_.type -eq "DeviceManagementConfigurationPolicy" }
    $change = @{}
    $event.resources.modifiedProperties | ForEach-Object { $change[$_.displayName] = $_.newValue }

    if ($change.source -ne "Deployment" -or $change."Target.Type" -ne "GroupAssignmentTarget") { continue }
    if ($new.displayName -notmatch $nameAndVersion) { continue }
    $name = $Matches.name
    $version = [version]"$($Matches.version).0"

    foreach ($policy in $policies) {
        if ($policy.name -match $nameAndVersion -and $Matches.name -eq $name -and [version]"$($Matches.version).0" -lt $version) {
            [pscustomobject]@{ New = $new.displayName; Old = $policy.name; OldId = $policy.id; GroupId = $change."Target.GroupId" }
        }
    }
}
if (-not $proposal) { Write-Host "No older version found." }

# 3. The proposal: exclude the group from the old version, only after a yes
foreach ($item in $proposal) {
    $url = "$graph/configurationPolicies/$($item.OldId)"
    $targets = @((Invoke-MgGraphRequest -Uri "$url/assignments" -OutputType PSObject).value.target)
    if (-not $targets -or $item.GroupId -in $targets.groupId) { continue }

    $group = (Invoke-MgGraphRequest -Uri "https://graph.microsoft.com/beta/groups/$($item.GroupId)?`$select=displayName" -OutputType PSObject).displayName
    Write-Host "$($item.New) is now assigned to $group. $($item.Old) is the old version."
    if ((Read-Host "Exclude $group from $($item.Old)? (y/n)") -ne "y") { continue }

    $targets += @{ "@odata.type" = "#microsoft.graph.exclusionGroupAssignmentTarget"; groupId = $item.GroupId }
    # Send the complete list: everything that is there now, plus the new exclude
    $body = @{ assignments = @($targets | ForEach-Object { @{ target = $_ } }) } | ConvertTo-Json -Depth 10
    Invoke-MgGraphRequest -Method POST -Uri "$url/assign" -Body $body -ContentType "application/json" | Out-Null
}
```

Run it after a ring has started:

```powershell
Connect-MgGraph -Scopes "DeviceManagementApps.Read.All", "DeviceManagementConfiguration.ReadWrite.All", "GroupMember.Read.All"
.\Example-ExcludeOldVersion.ps1
```

For every old version the script tells you what it found and asks what to do:

```text
Firewall v002 is now assigned to Ring1. Firewall v001 is the old version.
Exclude Ring1 from Firewall v001? (y/n):
```

With any other answer than y it changes nothing.

The script sends all existing assignments back, together with the new exclude. That is on purpose. If the assign action replaces the list, sending only the new exclude would remove All users and your fixed exceptions.

### What the example doesn't do

- It reads only the first page of every answer from Graph. With many policies or events you need the next pages too.
- It makes no backup and doesn't check the result.
- It skips an old version that has the same group as an included group. There you have to replace the include yourself.
- It only looks at policies in the settings catalog format.

Solve these points before you use something like this in production.

### The last ring

In the last ring the deployment replaces the groups on v002 with All users. There is no group in that event, so you exclude Ring3 from v001 yourself. If your last ring is your own group and v001 is assigned to that group, take the group out of v001.

You don't have to wait for a push while testing. Press Sync on the device in the portal. The new [Sync Status pane](https://patchmypc.com/blog/inside-intunes-new-sync-status-window/) then shows how many policies the device has reported back.

The overlap is the time between the start of the ring and the moment you exclude it, plus the time a device needs to check in.

## When you have to stop

Rolling forward is still my first choice. If you really have to go back, remember that pausing or cancelling a deployment doesn't undo the rings that already started. You have to do that yourself, for every policy in the release:

1. Cancel the deployment.
2. Remove the ring from the excluded groups of the old version.
3. Check that the old version is back on a test device.
4. Remove the ring from the new version.

This is the same idea as before: first in, then out.

## Clean up

After the last ring, v001 still has an All users assignment and three excludes. It reaches nobody, but it is still there. Before you delete it, check that:

- the deployment is completed;
- no device reports on v001 anymore;
- your fixed exceptions are on v002 as well;
- you have a backup of v001 with its assignments.

Do settings from v001 stay behind on your devices? Then look for a policy that still uses a deleted assignment filter. Patch My PC found a tenant where [one such policy blocked every removal](https://patchmypc.com/blog/intune-deleted-settings-policy-tattooing-issue/).

Give it a waiting period and then delete it. For the next release v002 is the old version, and you start again with v003.

### Sources

- [Intune deployments overview](https://learn.microsoft.com/en-us/intune/device-management/deployments/overview)
- [Assign policies in Microsoft Intune](https://learn.microsoft.com/en-us/intune/device-configuration/assign-device-profile)
- [Troubleshoot policies in Microsoft Intune](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/device-configuration/troubleshoot-policies-in-microsoft-intune)
- [List auditEvents (Graph beta)](https://learn.microsoft.com/en-us/graph/api/intune-auditing-auditevent-list?view=graph-rest-beta)
