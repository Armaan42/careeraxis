# User Flows: Settings

> Workflows for Account management

---

## 1. Master Flow: Changing Password

**Objective**: Rotate credentials.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant Auth_API
    participant Email_Svc
    
    User->>UI: Enter Old Password
    User->>UI: Enter New Password
    UI->>Auth_API: POST /change-password
    
    Auth_API->>Auth_API: Verify Old Password
    alt Match
        Auth_API->>Auth_API: Hash New Password
        Auth_API->>Auth_API: Save to DB
        Auth_API->>Email_Svc: Send "Security Alert: Password Changed"
        Auth_API-->>UI: 200 OK
        UI->>User: Success Toast
    else Mismatch
        Auth_API-->>UI: 401 Unauthorized
        UI->>User: Error "Incorrect Password"
    end
```

---

## 2. Secondary Flow: Enabling MFA

**Objective**: Higher security.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant Auth_API
    
    User->>UI: Toggle MFA ON
    UI->>Auth_API: Generate QR Code (TOTP)
    Auth_API-->>UI: Return QR Image
    
    User->>UI: Scan with Google Authenticator
    User->>UI: Enter 6-digit Code
    
    UI->>Auth_API: POST /mfa/verify
    Auth_API-->>UI: Success
    Auth_API->>User: Issue Backup Codes
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Weak Password | "123456" | Error "Too simple" |
| **TC-02** | Invalid Email | "bob@" | Error "Format invalid" |

---

## 4. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Sidebar** | `Security` Tab | Click | Load Form | `Tab: Security` |
| **Security** | `Change Pwd` Btn | Click | Validate Input | `Toast: Success` |
| **Security** | `Enable MFA` Tgl | Click | Generate QR | `Modal: MFA Setup` |
| **Billing** | `Manage Sub` Link | Click | Redirect | `External: Stripe Portal` |
| **Danger Zone** | `Delete Account` Btn | Click | Open Warning | `Modal: Confirm Delete` |

