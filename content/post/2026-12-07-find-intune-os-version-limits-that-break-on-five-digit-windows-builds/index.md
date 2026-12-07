---
title: "Find Intune OS Version Limits That Break On Five-Digit Windows Builds"
author: Sander Rozemuller
description: "Windows 11 build revisions now have five digits. Every upper OS version limit ending in .9999 turns away updated devices. Here is how to find all of them in one go with the Graph API."
url: "/find-intune-os-version-limits-that-break-on-five-digit-windows-builds/"
images:
  - "images/post/find-intune-os-version-limits-that-break-on-five-digit-windows-builds/image.png"
categories:
  - Microsoft Intune
  - Automation
date: 2026-12-07T08:00:00+01:00
tags:
  - Graph API
  - PowerShell
  - Compliance
  - Windows 11
---
On December 2, Microsoft published MC1575953 in the Message Center. The message looks small: Windows 11 build revisions have passed 9999 and now have five digits.

A build like `10.0.26200.10075`. That last part, `10075`, is the revision.

Many Intune environments have an upper OS version limit somewhere that ends in `.9999`. That used to mean "everything in this build". From now on, it means "everything in this build, except the devices that installed the latest update".

The Patch Tuesday update of December 8 brings five-digit revisions to more Windows 11 versions. So the morning after, the helpdesk might get the first calls: "My laptop says it is not compliant."

Microsoft lists where to look, but there is no tool to find it for you. In this blog I show which places are affected and how to find all of them at once with the Graph API.

{{< toc >}}

## What changed
The Windows OS version has four parts: `major.minor.build.revision`. For years, the revision of a Windows build never got past four digits. That is why `.9999` became the standard way to say "the highest revision of this build".

The non-security preview update KB5132057 of November 19 changed that, with builds `26200.10075` and `26300.10075`. According to [Hamet Benoit's post](https://blog.hametbenoit.info/2026/12/07/intune-windows-get-ready-for-windows-11-5-digits-build-number/), the December update brings 24H2, 25H2 and 26H2 to five digits as well.

Intune compares OS versions part by part, so `10.0.26200.10075` is higher than `10.0.26200.9999`. A device on the newest update falls outside a range that ends in `.9999`.

Intune accepts values up to 65535 for each part of the version, and that is the fix Microsoft gives: change `10.0.26200.9999` into `10.0.26200.65535`.

{{< notice "info" >}}
Only upper limits are a problem. A minimum OS version like `10.0.26200.7000` keeps working, because a five-digit revision is always higher than a four-digit one.
{{< /notice >}}

## Where it hurts
MC1575953 and the community posts name these places to look for `.9999` values:

| Where | What happens when the device falls outside the range |
|---|---|
| Compliance policy, maximum OS version | The device becomes noncompliant. After the grace period, Conditional Access blocks Outlook, Teams and the rest. |
| Compliance policy, valid operating system builds | Same as above. |
| Enrollment restriction, maximum OS version | New devices can't enroll. |
| Assignment filter | The device drops out of the assignment. Policies and apps don't reach it anymore. |
| Dynamic group | The device leaves the group, and with it every assignment to that group. |
| Windows app protection, maximum OS version | The app gets blocked, shows a warning or gets wiped, depending on the setting. |
| Scripts and reports | Whatever your own logic does with it. |

The compliance policy is the one most people think of. But the filter and the dynamic group are the nasty ones. A noncompliant device at least shows up in a report. A device that silently drops out of a group just stops getting its configuration, and nobody notices.

## Finding it manually
In the portal, you find it like this:

1. Open every Windows compliance policy and check **Device Properties** for **Maximum OS version**, **Maximum OS version for mobile devices** and **Valid operating system builds**.
2. Open every enrollment restriction and check the Windows **maximum** version.
3. Read every assignment filter rule.
4. Read every dynamic group rule.
5. Check the conditional launch settings of every Windows app protection policy.
6. Then guess which devices are already on a five-digit revision.

For a small tenant that is doable. With fifty compliance policies and a hundred filters it isn't, and for an MSP with twenty tenants, forget it.

## Finding it with the Graph API
Everything we need is in Graph:

| Object | Endpoint (beta) | Properties to check |
|---|---|---|
| Compliance policy | `/deviceManagement/deviceCompliancePolicies` | `osMaximumVersion`, `mobileOsMaximumVersion`, `validOperatingSystemBuildRanges[].highestVersion` |
| Enrollment restriction | `/deviceManagement/deviceEnrollmentConfigurations` | `platformRestriction.osMaximumVersion` (with `platformType` = `windows`), `windowsRestriction.osMaximumVersion` |
| App protection | `/deviceAppManagement/windowsManagedAppProtections` | `maximumRequiredOsVersion`, `maximumWarningOsVersion`, `maximumWipeOsVersion` |
| Assignment filter | `/deviceManagement/assignmentFilters` | `rule` |
| Dynamic group | `/groups` (v1.0) | `membershipRule` |
| Managed device | `/deviceManagement/managedDevices` | `osVersion` |

I use the beta endpoint for the Intune objects. `validOperatingSystemBuildRanges` and the Windows app protection policies are only available in beta.

The permissions are all read permissions:

- `DeviceManagementConfiguration.Read.All`
- `DeviceManagementServiceConfig.Read.All`
- `DeviceManagementApps.Read.All`
- `DeviceManagementManagedDevices.Read.All`
- `Group.Read.All`

In the examples below I use the Microsoft.Graph.Authentication PowerShell module.

```powershell
Install-Module Microsoft.Graph.Authentication -Repository PSGallery
Connect-MgGraph -Scopes DeviceManagementConfiguration.Read.All, DeviceManagementServiceConfig.Read.All, DeviceManagementApps.Read.All, DeviceManagementManagedDevices.Read.All, Group.Read.All
```

### Two small helpers
Graph returns results in pages, so I start with a function that follows the `@odata.nextLink` until everything is in.

```powershell
function Get-GraphAll {
    param ([Parameter(Mandatory)][string]$Uri)
    $items = [System.Collections.Generic.List[object]]::new()
    do {
        $response = Invoke-MgGraphRequest -Method GET -Uri $Uri -OutputType PSObject
        foreach ($item in $response.value) { $items.Add($item) }
        $Uri = $response.'@odata.nextLink'
    } while ($Uri)
    return $items
}
```

The second helper decides whether a value is a problem. It casts the value to a `[version]` object, so PowerShell compares it part by part, just like Intune does.

```powershell
function Get-BoundVerdict {
    param ([string]$Value)
    if ([string]::IsNullOrWhiteSpace($Value)) { return $null }
    $parsed = $null
    if (-not [version]::TryParse($Value, [ref]$parsed)) { return $null }
    if ($parsed.Revision -lt 0) { return $null }      # no revision part
    if ($parsed.Revision -eq 9999) { return 'Fix' }
    if ($parsed.Revision -lt 10000) { return 'Check' }
    return $null
}
```

A bound that ends in `.9999` gets `Fix`, because it excludes the new revisions for sure.
A bound with another four-digit revision, like `10.0.22631.4890`, gets `Check`. Someone may have pinned that build on purpose, so you decide.

### Compliance policies
In my [blog about governing OS versions](/governing-os-versions-in-microsoft-intune-automated/) I explained that all compliance policies share one endpoint. You select the Windows policies with an `isof()` filter.

```powershell
$uri = "beta/deviceManagement/deviceCompliancePolicies?`$filter=isof('microsoft.graph.windows10CompliancePolicy')"
foreach ($policy in Get-GraphAll -Uri $uri) {
    foreach ($property in 'osMaximumVersion', 'mobileOsMaximumVersion') {
        Get-BoundVerdict $policy.$property
    }
    foreach ($range in $policy.validOperatingSystemBuildRanges) {
        Get-BoundVerdict $range.highestVersion
    }
}
```

Don't forget `validOperatingSystemBuildRanges`. That is the **Valid operating system builds** list in the portal. Every range has its own `highestVersion`, and those often end in `.9999` too.

### Enrollment restrictions
Enrollment restrictions come in two shapes. The default restriction (`platformRestrictions`) has a separate block per platform, so for Windows you need `windowsRestriction`. The restrictions you create yourself (`singlePlatformRestriction`) have one `platformRestriction` block and a `platformType`.

```powershell
foreach ($config in Get-GraphAll -Uri 'beta/deviceManagement/deviceEnrollmentConfigurations') {
    if ($config.platformRestriction -and $config.platformType -eq 'windows') {
        Get-BoundVerdict $config.platformRestriction.osMaximumVersion
    }
    if ($config.windowsRestriction) {
        Get-BoundVerdict $config.windowsRestriction.osMaximumVersion
    }
}
```

### Windows app protection
For Windows app protection, only the maximum values matter. Each one has its own action: block, warn or wipe.

```powershell
foreach ($policy in Get-GraphAll -Uri 'beta/deviceAppManagement/windowsManagedAppProtections') {
    foreach ($property in 'maximumRequiredOsVersion', 'maximumWarningOsVersion', 'maximumWipeOsVersion') {
        Get-BoundVerdict $policy.$property
    }
}
```

### Assignment filters
Filters have no version property. The version sits inside the rule, which is a string, so we search the text.

Windows filters can use two properties:

- `operatingSystemVersion` is compared as a version (`-lt`, `-le`, `-gt` and so on). `(device.operatingSystemVersion -lt 10.0.26200.9999)` excludes `10.0.26200.10075`.
- `osVersion` is a string property (`-startsWith`, `-in`, `-eq`). Microsoft deprecated it, but it still works and is still used a lot.

```powershell
$versionCompare = 'operatingSystemVersion\s+-(lt|le)\s+"?(\d+\.\d+\.\d+\.\d{1,4})"?(?![\d.])'
$stringCompare  = 'osVersion\s+-(eq|ne|in|notIn|startsWith|contains|notContains)\s+[^)]*?(\d+\.\d+\.\d+\.\d{1,4})(?![\d.])'

$uri = "beta/deviceManagement/assignmentFilters?`$select=id,displayName,platform,rule"
foreach ($filter in @(Get-GraphAll -Uri $uri).Where({ $_.platform -eq 'windows10AndLater' })) {
    foreach ($match in [regex]::Matches($filter.rule, $versionCompare, 'IgnoreCase')) {
        Get-BoundVerdict $match.Groups[2].Value
    }
    foreach ($match in [regex]::Matches($filter.rule, $stringCompare, 'IgnoreCase')) {
        'Check'
    }
}
```

For `operatingSystemVersion` I only look at `-lt` and `-le`, because only an upper limit can exclude the higher revision.
For `osVersion` I flag every full version with a four-digit revision as `Check`. With string logic you can't tell from the outside what the rule author meant.

### Dynamic groups
Dynamic groups live in Entra ID, so they come from `/groups`. Filter on `groupTypes` to get only the dynamic ones.

```powershell
$uri = "v1.0/groups?`$filter=groupTypes/any(c:c eq 'DynamicMembership')&`$select=id,displayName,membershipRule"
$groupPattern = 'deviceOSVersion[^)]*?((\d+\.\d+\.\d+\.\d{1,4})(?![\d.])|\\d\{4\}|\[0-9\]\{4\})'
foreach ($group in Get-GraphAll -Uri $uri) {
    if ($group.membershipRule -notmatch 'deviceOSVersion') { continue }
    [regex]::Matches($group.membershipRule, $groupPattern, 'IgnoreCase')
}
```

In dynamic membership rules, `deviceOSVersion` is a string without version comparison. The risk sits in rules like `-eq "10.0.22631.4890"`, or in a `-match` regex that expects exactly four digits, like `^10\.0\.26100\.\d{4}$`. The pattern above catches both. A `-startsWith "10.0.26100"` is fine and isn't flagged.

{{< notice "warning" >}}
This check is a heuristic. A regex can be written in many ways. Treat every dynamic group finding as `Check`, open the rule and read it.
{{< /notice >}}

### Scripts
MC1575953 also mentions scripts. The content of platform scripts, remediations and custom compliance scripts is available in Graph, base64 encoded. You only get it with a GET on a single script, not on the list.

```powershell
$item = Invoke-MgGraphRequest -Method GET -Uri "beta/deviceManagement/deviceHealthScripts/$id" -OutputType PSObject
$text = [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($item.detectionScriptContent))
$text -match '\b9999\b'
```

The same works for `deviceManagementScripts` (`scriptContent`) and `deviceComplianceScripts` (`detectionScriptContent`). Searching for `9999` is crude, but it is a quick way to find the scripts worth reading.

### How many devices are already affected?
To see whether it hurts right now, count the Windows devices that already report a revision of 10000 or higher.

```powershell
$uri = "beta/deviceManagement/managedDevices?`$filter=operatingSystem eq 'Windows'&`$select=id,deviceName,osVersion"
$devices = @(Get-GraphAll -Uri $uri)
$fiveDigit = $devices.Where({
    $v = $null
    [version]::TryParse($_.osVersion, [ref]$v) -and $v.Revision -ge 10000
})
$fiveDigit | Group-Object { ([version]$_.osVersion).Build } | Select-Object Name, Count
```

If that number is zero today, it probably won't be after Patch Tuesday.

## Watch out for your own sorting
While writing this post, I went back to my own [OS version governance script](/governing-os-versions-in-microsoft-intune-automated/). That script calculates the n -1 build from the device inventory with this line:

```powershell
$secondHighest = ($devices.osVersion | Sort-Object -Descending | Select-Object -Unique)[1]
```

That sorts the versions as text, and as text `9` is higher than `1`:

```powershell
'10.0.26200.10075', '10.0.26200.9999' | Sort-Object -Descending
# 10.0.26200.9999
# 10.0.26200.10075
```

The newest build ends up at the bottom. The script then writes an older build into the compliance policy as the minimum, so the policy gets less strict without any error or warning.

The fix is to sort on a `[version]` object:

```powershell
$secondHighest = ($devices.osVersion | Sort-Object { [version]$_ } -Descending -Unique)[1]
```

Check your own scripts and reports for this too: anything that sorts or compares OS versions as text. String comparison was never correct for versions, but as long as every revision had four digits, you didn't notice.

## Bringing it all together
I put all parts above together in one read-only script. It checks compliance policies, enrollment restrictions, Windows app protection, filters, dynamic groups and scripts, and counts the devices that are already on a five-digit revision.

```powershell
./Find-FiveDigitRevisionBlockers.ps1 -ExportPath ./five-digit-findings.csv
```

The output is a list with a verdict per object. An example:

```basic
Verdict Type                   Name                       Setting                               Value
------- ----                   ----                       -------                               -----
Check   Dynamic group          Windows 11 24H2 devices    deviceOSVersion                       \d{4}
Fix     Assignment filter      Windows 11 current builds  operatingSystemVersion -lt            10.0.26200.9999
Fix     Compliance policy      Windows 11 - OS version    osMaximumVersion                      10.0.26200.9999
Fix     Enrollment restriction Windows corporate          platformRestriction.osMaximumVersion  10.0.26200.9999
```

Every `Fix` is a value you change from `.9999` into `.65535`. Every `Check` is something to open and read.

The script doesn't change anything, on purpose. Device platform restrictions can't be updated with an app registration anyway (I wrote about that in the [governance post](/governing-os-versions-in-microsoft-intune-automated/)), and for filters and groups I want a person to read the rule before it changes.

You can find the script at my [GitHub repository](https://github.com/srozemuller/IntuneAutomation).

## Sources
- [MC1575953: Review max OS version limits as Windows 11 build revision numbers move to five digits](https://mc.merill.net/message/MC1575953)
- [Windows compliance settings in Intune](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-windows-settings)
- [Filter device properties](https://learn.microsoft.com/en-us/intune/fundamentals/filters/ref-device-properties)
- [Dynamic membership rules for groups](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership)
- [Hamet Benoit: Get ready for Windows 11 5 digits build number](https://blog.hametbenoit.info/2026/12/07/intune-windows-get-ready-for-windows-11-5-digits-build-number/)

{{< bye >}}
