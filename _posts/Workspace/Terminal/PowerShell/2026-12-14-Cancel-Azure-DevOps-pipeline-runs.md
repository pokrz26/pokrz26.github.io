---
title: Cancel Azure DevOps pipeline runs with PowerShell
date: 2026-12-14 20:38:00 +0100
categories: [Workspace, Terminal, PowerShell]
tags: [powershell, azure-devops, pipelines, azure-cli, api]
description: Cancel queued and running Azure DevOps pipeline runs using PowerShell and the REST API.
---

## Prerequisites

- Install Azure CLI and sign in with `az login` to the tenant associated with your Azure DevOps organization.
- Use an account with permission to view and cancel builds for the pipeline.
- Replace the organization name, project name, and pipeline ID in the script.

<!-- markdownlint-capture -->
<!-- markdownlint-disable -->
> This script requests cancellation of all matching queued and running builds. Check the pipeline ID before running it.
{: .prompt-warning }
<!-- markdownlint-restore -->

## Cancel pipeline runs

The Build API uses `notStarted` and `postponed` for queued builds and `inProgress` for running builds. The script collects all matching pages before requesting cancellation.

```powershell
$organization = "<organization-name>"
$project = "<project-name>"
$pipelineId = <pipeline-id>

$token = az account get-access-token `
  --resource 499b84ac-1321-427f-aa17-267ca6975798 `
  --query accessToken `
  --output tsv

if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($token)) {
  throw "Failed to get an Azure DevOps access token."
}

$headers = @{
  Authorization = "Bearer $token"
}

$organizationPath = [uri]::EscapeDataString($organization)
$projectPath = [uri]::EscapeDataString($project)
$baseUrl = "https://dev.azure.com/$organizationPath/$projectPath/_apis/build/builds"
$builds = @()

foreach ($status in @("inProgress", "notStarted", "postponed")) {
  $continuationToken = $null
  do {
    $url = "${baseUrl}?definitions=$pipelineId&statusFilter=$status&api-version=7.1"
    if ($continuationToken) {
      $url += "&continuationToken=$([uri]::EscapeDataString($continuationToken))"
    }

    $response = Invoke-RestMethod -Uri $url -Headers $headers -ResponseHeadersVariable responseHeaders
    $builds += $response.value
    $continuationToken = $responseHeaders["x-ms-continuationtoken"] | Select-Object -First 1
  } while ($continuationToken)
}

$body = @{
  status = "cancelling"
} | ConvertTo-Json

foreach ($build in $builds) {
  Write-Host "Requesting cancellation of build $($build.id) - $($build.buildNumber)"

  Invoke-RestMethod `
    -Uri "$baseUrl/$($build.id)?api-version=7.1" `
    -Method PATCH `
    -Headers $headers `
    -ContentType "application/json" `
    -Body $body
}
```

The requests initiate cancellation; they do not wait for each build to finish cancelling. Builds queued after the listing may need a separate run of the script.

For details, see the Azure DevOps REST API documentation for [listing builds](https://learn.microsoft.com/en-us/rest/api/azure/devops/build/builds/list?view=azure-devops-rest-7.1) and [updating a build](https://learn.microsoft.com/en-us/rest/api/azure/devops/build/builds/update-build?view=azure-devops-rest-7.1).
