# Cordova Shared Token Plugin

A custom Apache Cordova plugin that enables secure token sharing between multiple iOS applications using Apple's **Shared Keychain** mechanism.

The plugin is designed to support secure App-to-App Single Sign-On (SSO) scenarios where multiple applications developed under the same Apple Developer Team need to access a common authentication token without requiring users to authenticate separately in each application.

## Overview

The `cordova-plugin-shared-token` plugin provides a simple JavaScript interface for storing, retrieving, and deleting authentication tokens through the native iOS Keychain.

It uses Apple's Keychain Services API with a shared Keychain Access Group, allowing authorized applications signed by the same Apple Developer Team to securely access the same Keychain items.

### Key Features

- **Cross-Application Token Sharing:** Share authentication tokens between multiple iOS applications.
- **Secure Storage:** Uses Apple's native Keychain Services instead of browser storage or application preferences.
- **Shared Keychain Access:** Supports access to shared Keychain items through a common Keychain Access Group.
- **Simple JavaScript API:** Provides straightforward methods to store, retrieve, and delete tokens.
- **Native iOS Implementation:** Implements Keychain operations using Swift.
- **Device-Only Storage:** Uses `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` to restrict Keychain item migration to other devices.

## Architecture

The plugin acts as a bridge between the Cordova JavaScript layer and the native iOS Keychain Services.

```text
       Application A (OSS)
               |
               |
        Shared Token Plugin
               |
               |
        Apple Shared Keychain
               |
               |
        Shared Token Plugin
               |
               |
        Application B (UA)
```

Both applications must be configured with the same Keychain Access Group and signed using the same Apple Developer Team.

### Keychain Configuration

The plugin uses the following Keychain attributes:

| Attribute | Value |
|---|---|
| Keychain Item Class | `kSecClassGenericPassword` |
| Service | `com.dfn.shared.amtoken` |
| Account | `AMToken` |
| Access Group | `$(AppIdentifierPrefix)com.dfn.shared` |
| Accessibility | `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` |
| Encoding | UTF-8 |

The authentication token is stored as a generic password Keychain item.

## Installation

Install the plugin directly from GitHub using Cordova CLI:

```bash
cordova plugin add https://github.com/LakshanDFN/cordova-plugin-shared-token.git
```

Alternatively, install a specific branch:

```bash
cordova plugin add github:LakshanDFN/cordova-plugin-shared-token#main
```

After installation, rebuild the iOS application:

```bash
cordova platform rm ios
cordova platform add ios
cordova build ios
```

## iOS Configuration

**Important:** Both applications must be configured with the same Keychain Access Group to enable cross-application token sharing.

### 1. Enable Keychain Sharing

Open the iOS project in Xcode.

For both applications:

1. Select the application target.
2. Navigate to **Signing & Capabilities**.
3. Add the **Keychain Sharing** capability.
4. Add the following Keychain Access Group:

```text
$(AppIdentifierPrefix)com.dfn.shared
```

### 2. Verify Entitlements

Ensure both applications have the following entitlement configured:

```xml
<key>keychain-access-groups</key>
<array>
    <string>$(AppIdentifierPrefix)com.dfn.shared</string>
</array>
```

**Important considerations:**

- Both applications must belong to the same Apple Developer Team.
- Both applications must have valid provisioning profiles containing the required Keychain Sharing entitlement.
- The Keychain Access Group must match exactly across both applications.
- The App Identifier Prefix must resolve to the same value for both applications.

Without the correct signing and entitlement configuration, cross-application Keychain access will fail.

## Usage

The plugin exposes three JavaScript methods:

| Method | Description |
|---|---|
| `storeToken(token, success, error)` | Stores or updates the authentication token in the shared Keychain. |
| `getToken(success, error)` | Retrieves the previously stored authentication token. |
| `deleteToken(success, error)` | Deletes the stored authentication token from the shared Keychain. |

### 1. Store Token

Use this method to save an authentication token from the application.

```javascript
var token = "YOUR_AUTHENTICATION_TOKEN";

SharedToken.storeToken(
    token,
    function (result) {
        console.log("Token stored successfully:", result);
    },
    function (error) {
        console.error("Failed to store token:", error);
    }
);
```

The token will be stored in the shared Keychain and can subsequently be accessed by other authorized applications.

### 2. Retrieve Token

Use this method to retrieve the authentication token from the shared Keychain.

```javascript
SharedToken.getToken(
    function (token) {
        if (token) {
            console.log("Token retrieved successfully");

            // Continue with the authentication flow.
        } else {
            console.log("No token available in shared Keychain");
        }
    },
    function (error) {
        console.error("Failed to retrieve token:", error);
    }
);
```

The retrieved token can be used to initiate the application's authentication or SSO flow.

### 3. Delete Token

Use this method when the user logs out or when the shared authentication token is no longer required.

```javascript
SharedToken.deleteToken(
    function (result) {
        console.log("Token deleted successfully:", result);
    },
    function (error) {
        console.error("Failed to delete token:", error);
    }
);
```

Deleting the token removes the corresponding Keychain item from the shared Keychain Access Group, making it unavailable to other applications using that item.

## Implementation Details

The plugin consists of the following main components:

| File | Description |
|---|---|
| `plugin.xml` | Defines the Cordova plugin configuration, native source integration, and required iOS framework. |
| `www/SharedToken.js` | Exposes the JavaScript API to the Cordova application. |
| `src/ios/SharedToken.swift` | Implements native iOS Keychain operations using Apple's Security framework. |

### Native Keychain Operations

The native implementation uses the following Apple Security framework functions:

- `SecItemAdd` – Adds a new authentication token to the Keychain.
- `SecItemCopyMatching` – Retrieves an existing authentication token.
- `SecItemDelete` – Deletes an existing authentication token.

The plugin uses a generic password Keychain item with a predefined service and account to ensure both applications access the same stored token.

## Security Considerations

- Authentication tokens are stored in the native iOS Keychain rather than browser storage, local storage, or application preferences.
- Access to shared Keychain items is restricted through Apple's Keychain Access Group and application signing entitlements.
- Both applications must be authorized to access the configured Keychain Access Group.
- The `ThisDeviceOnly` accessibility setting prevents the Keychain item from migrating to another device through backup or restoration.
- Applications should delete shared authentication tokens when the user logs out or when the authentication session is invalidated.
- Token validity, expiration, and authorization must still be validated by the backend services.

**Note:** Shared Keychain access provides secure storage and controlled access between authorized applications. It does not independently authenticate users or validate the token's authorization.

## Troubleshooting

| Issue | Possible Cause | Recommended Action |
|---|---|---|
| Unable to retrieve token | Token has not been stored or does not exist. | Verify that the token was successfully stored. |
| Keychain access denied | Incorrect Keychain Sharing entitlement. | Verify the Keychain Access Group in both applications. |
| Token unavailable in another application | Different App Identifier Prefix or access group. | Verify Apple Developer Team and provisioning configuration. |
| Keychain operation failed | Invalid Keychain configuration or native operation error. | Check the native error returned by the plugin. |
| Plugin unavailable in JavaScript | Plugin not installed or application not rebuilt. | Verify plugin installation and rebuild the Cordova application. |

## Dependencies

- Apache Cordova
- iOS platform
- Swift
- Apple Security Framework
- Apple Keychain Sharing capability

## Limitations

- The shared Keychain functionality requires native iOS configuration.
- Both applications must be signed and provisioned with access to the same Keychain Access Group.
- The plugin provides token storage and retrieval functionality; the authentication and SSO workflow must be implemented by the consuming applications.
- The plugin does not replace backend authentication, authorization, or token validation mechanisms.

## License

Specify the applicable license for this project before distributing or publishing it.

---

**Developed for secure App-to-App authentication and Single Sign-On integration using native iOS Shared Keychain capabilities.**
