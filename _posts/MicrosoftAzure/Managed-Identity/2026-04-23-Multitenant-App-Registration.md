---
title: Multitenant App Registration in Azure AD
date: 2026-04-23 14:04:00 +0200
categories: [Microsoft Azure, Managed Identity]
tags: [azure, managed identity, service principal, app registration, multitenant, easyauth]
description: Configure a multitenant app registration and Easy Auth with Microsoft Entra ID.
---

## Document Information

- **Azure CLI Version:** 2.80.0
- **PowerShell Version:** 7.5.4

## Overview

To enable an app registration across multiple tenants, you need to:

1. Configure the app registration as multitenant in the source tenant
2. Create a service principal in each destination tenant where you want to use the app

## Prerequisites

- Azure CLI installed
- Appropriate permissions in both source and destination tenants
- App Owner or Application Administrator role in the source tenant
- Cloud Application Administrator or Application Administrator role in the destination tenant

## Configuration Steps

### Step 1: Connect to Source Tenant

#### If the tenant has a subscription

List and select the appropriate subscription:

```powershell
# List all subscriptions
az account list `
  --all

# Find specific subscription by name
az account list `
  --all `
  --query "[?contains(name, '<subscription-name>')].{Id:id, Name:name}"

# Set active subscription
az account set `
  -s <subscription-id>
```

#### If the tenant has no subscription

Connect directly to the tenant:

```powershell
# List available tenants
az account tenant list

# Login to specific tenant without subscription
az login `
  --tenant <tenant-id> `
  --allow-no-subscriptions
```

### Step 2: Configure Multitenant Support

#### Find your app registration

```powershell
# Find app by display name and get its ID
$clientId = az ad app list `
  --filter "displayName eq 'YourAppName'" `
  --query '[0].appId' `
  -o tsv
```

#### Update the sign-in audience

```powershell
# Configure app registration for multitenant access
az ad app update `
  --id $clientId `
  --sign-in-audience AzureADMultipleOrgs
```

**Note:** Available sign-in audience values:

- `AzureADMyOrg` - Single tenant
- `AzureADMultipleOrgs` - Multitenant (any Azure AD tenant)
- `AzureADandPersonalMicrosoftAccount` - Multitenant + personal Microsoft accounts
- `PersonalMicrosoftAccount` - Personal Microsoft accounts only

### Step 3: Connect to Destination Tenant

Use the same authentication steps from [Step 1](#step-1-connect-to-source-tenant) to connect to the destination tenant where you want to provision the app.

### Step 4: Create Service Principal in Destination Tenant

Once connected to the destination tenant, create the service principal:

```powershell
# Create service principal using the app registration's client ID
az ad sp create `
  --id $clientId
```

This provisions the application in the destination tenant and allows you to assign it permissions and roles.

## Verification

To verify the service principal was created successfully:

```powershell
# List service principals by app ID
az ad sp list `
  --filter "appId eq '${clientId}'" `
  --query '[].{DisplayName:displayName, ObjectId:id}'
```

## Configure Easy Auth for a Multitenant Application

These steps use the existing multitenant app registration with an Azure App Service web app, Azure Functions app, or Azure Container App. The Azure resource and the app registration can be in different tenants. This example uses the global Azure cloud and work or school accounts.

### 1. Configure the app registration

1. In the [Microsoft Entra admin center](https://entra.microsoft.com/), select the source tenant and open **App registrations** > your application.
2. Under **Authentication**, confirm that **Supported account types** allows accounts in any organizational directory.

#### Browser sign-in through Easy Auth

For Easy Auth to sign users in directly, configure the following:

1. Under **Authentication** > **Platform configurations**, add a **Web** platform and register the exact redirect URI:

   ```text
   https://<application-hostname>/.auth/login/aad/callback
   ```

   Use the hostname users will access, such as the default hostname or a configured custom domain. Register a separate redirect URI for each hostname or App Service deployment slot used for sign-in.
2. Under **Certificates & secrets** > **Client secrets**, create a secret and copy its **Value** for the Easy Auth configuration. Store it securely and rotate it before it expires.
3. For Container Apps, enable **ID tokens (used for implicit and hybrid flows)** under the app registration's **Authentication** settings, as described in the [Container Apps authentication guide](https://learn.microsoft.com/en-us/azure/container-apps/authentication-entra).

#### API using the on-behalf-of flow

If the application only receives bearer tokens and does not sign users in directly, it does not need the Easy Auth callback URI for that API-only flow. The calling application handles user sign-in and may need its own redirect URI. Configure the API registration under **Expose an API** with a custom Application ID URI and delegated scope, and grant the calling application consent to that scope in each destination tenant as required.

If the API also calls a downstream API on behalf of the user, configure and consent to the downstream delegated permissions. The middle-tier API must authenticate its own token exchange with a client credential, such as a secret or certificate. The credential used by the API for this exchange is separate from the Easy Auth browser sign-in configuration. See the [Microsoft Entra on-behalf-of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow).

### 2. Configure the Microsoft identity provider

1. In the [Azure portal](https://portal.azure.com/), open the web app, function app, or container app. For App Service and Functions, select **Settings** > **Authentication**; for Container Apps, select **Security** > **Authentication**. Select **Add identity provider**.
2. Select **Microsoft**. For App Service and Functions, select **Workforce configuration**. Choose **Provide the details of an existing app registration** and enter the registration's **Application (client) ID**. For browser sign-in, also enter the client secret value.
3. Set the **Issuer URL** to:

   ```text
   https://login.microsoftonline.com/common/v2.0
   ```

   If the provider already exists, edit it from the **Authentication** page and update its issuer URL. A tenant-specific issuer limits sign-in to that tenant. The registration's supported account types still determine which account types can sign in; `AzureADMultipleOrgs` does not permit personal Microsoft accounts.
4. Configure tenant, client application, and identity restrictions as appropriate. For App Service and Functions, **Additional checks** includes **Allow requests from specific tenants**; add the allowed tenant IDs, including the source tenant if its users need access. For Container Apps, enforce any required tenant allowlist in application authorization, including validation of the issuer and tenant ID.
5. Set **Restrict access** to **Require authentication**. Choose **HTTP 302 Found redirect** for a browser-based website or **HTTP 401 Unauthorized** for an API. Select **Add** or save the provider.

For an API that accepts access tokens, add an **Allowed token audience** when the API accepts a custom Application ID URI; do not confuse audiences with allowed client application IDs. Easy Auth validates incoming tokens, but the application must perform any on-behalf-of token exchange and authorization it needs. See the Microsoft guides for [App Service and Functions](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-provider-aad) and [Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/authentication-entra).

<!-- markdownlint-capture -->
<!-- markdownlint-disable -->
> Multitenant Easy Auth does not by itself restrict access to your approved tenants or authorize individual users. Configure tenant restrictions and apply any required user, role, or application authorization in your app. Creating a service principal in the destination tenant does not itself grant consent to requested API permissions; user or administrator consent may still be required.
{: .prompt-warning }
<!-- markdownlint-restore -->

For Container Apps, Easy Auth protects the main HTTP ingress port only, not additional TCP ports. Use HTTPS and disable `allowInsecure` on ingress. See [Container Apps authentication considerations](https://learn.microsoft.com/en-us/azure/container-apps/authentication#considerations-for-using-built-in-authentication).
