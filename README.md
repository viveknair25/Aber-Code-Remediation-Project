# RAK PSD Aber Application - Security Fixes Batch 2
## Web Pages and Master Page Security Remediation

**Document Version:** 1.0  
**Created:** February 2026  

---

## CRITICAL SECURITY ISSUE FOUND

### ⚠️ LoginDetails.txt - MUST DELETE IMMEDIATELY

```
Username: admin
Password: Aber_2020$
```

**This file contains plaintext credentials and MUST be deleted from the server immediately!**
This is the same password found hardcoded in `PublicFunctions.vb`.

---

## Files Modified with Security Fixes

### 1. Home_aspx.vb
**Vulnerability:** Raw SQL queries without parameterization
**Fix:** Replaced `DBManager.Getdatatable("select * from...")` with parameterized methods

**Before (Vulnerable):**
```vb
Dim dtSlider As DataTable = DBManager.Getdatatable("select * from tblSliders where isnull(Isdeleted,0)=0")
```

**After (Secure):**
```vb
Private Function GetSlidersSecure() As DataTable
    Using conn As New SqlConnection(DBManager.GetConnectionString())
        conn.Open()
        Dim cmd As New SqlCommand("SELECT * FROM tblSliders WHERE ISNULL(IsDeleted, 0) = 0", conn)
        Dim adapter As New SqlDataAdapter(cmd)
        adapter.Fill(dt)
    End Using
    Return dt
End Function
```

---

### 2. FAQ_aspx.vb
**Vulnerability:** SQL injection in `GetLockupTypeDT` call (line 38)
**Attack Vector:** `Id='" & ddlCategory.SelectedValue & "'`

**Before (Vulnerable):**
```vb
dtCategories = PublicFunctions.GetLockupTypeDT("FAQ_CATEGORIES", "Id='" & ddlCategory.SelectedValue & "'")
```

**After (Secure):**
```vb
If Integer.TryParse(ddlCategory.SelectedValue, selectedValue) AndAlso selectedValue > 0 Then
    dtCategories = GetLookupByCategoryIdSecure("FAQ_CATEGORIES", selectedValue)
End If
```

---

### 3. CustomerServiceCenters_aspx.vb
**Vulnerabilities (MULTIPLE):**

| Line | Vulnerability | Attack Vector |
|------|---------------|---------------|
| 94 | SQL Injection | String concatenation in `CollectConditions()` |
| 121 | SQL Injection | `Category ='" & POICategoryId & "'"` |
| 136 | SQL Injection | `poiid ='" & POIId & "'"` |
| 188 | XSS | Unsanitized data in `infoWindow` HTML |

**Fixes Applied:**
- Replaced all string concatenation with parameterized queries
- Added `Integer.TryParse()` validation for all IDs
- Added `HttpUtility.HtmlEncode()` for all output in map info windows
- Created `GetSelectedCategoriesSecure()` and `GetSelectedServicesSecure()` methods

---

### 4. Master_master.vb
**Vulnerability:** SQL injection in `isEmailExist()` (line 72)

**Before (Vulnerable):**
```vb
dtType = DBManager.Getdatatable("select Id from tblNewsletter where Email ='" & txtEmailAddress.Text.Trim & "'")
```

**After (Secure):**
```vb
Private Function CheckEmailExistsSecure(email As String) As Boolean
    Using conn As New SqlConnection(DBManager.GetConnectionString())
        Dim cmd As New SqlCommand("SELECT COUNT(*) FROM tblNewsletter WHERE Email = @Email", conn)
        cmd.Parameters.AddWithValue("@Email", email)
        Return Convert.ToInt32(cmd.ExecuteScalar()) > 0
    End Using
End Function
```

---

### 5. Global.asax
**Issues:** Missing security headers, no error handling

**Security Enhancements Added:**
- Added `X-Frame-Options: SAMEORIGIN` (prevent clickjacking)
- Added `X-Content-Type-Options: nosniff`
- Added `X-XSS-Protection: 1; mode=block`
- Added `Referrer-Policy: strict-origin-when-cross-origin`
- Added `Content-Security-Policy` header
- Added secure error handling (no information leakage)
- Added request validation (blocks suspicious patterns)
- Added path traversal protection
- Added session security (HttpOnly, Secure, SameSite cookies)

---

## Files Unchanged (No Security Issues Found)

| File | Reason |
|------|--------|
| Default.aspx | Static content only |
| Default_aspx.vb | Empty code-behind |
| FAQ.aspx | ASPX markup only |
| Fees.aspx | Static content |
| Fees_aspx.vb | Uses secure `GetLockupTypeDT` without user input |
| Fines.aspx | Static content |
| Fines_aspx.vb | Uses secure `GetLockupTypeDT` without user input |
| Help.aspx | Static content |
| Help_aspx.vb | Empty code-behind |
| Home.aspx | ASPX markup only |
| Master.master | Static markup (language links are safe) |
| NewsDetails.aspx | ASPX markup only |
| libman.json | Configuration file |

---

## Potential XSS in Master.master

**Note:** The Master.master file has potential XSS in language links:
```asp
<a href='<%= "../EN" + Request.RawUrl %>'>English</a>
```

While `Request.RawUrl` is URL-encoded by ASP.NET, for maximum security consider:
```asp
<a href='<%= "../EN" + HttpUtility.HtmlAttributeEncode(Request.RawUrl) %>'>English</a>
```

---

## Required Web.config Changes

Add these security settings to Web.config:

```xml
<system.web>
    <!-- Enable request validation -->
    <pages validateRequest="true" />
    
    <!-- Set secure session cookie -->
    <httpCookies httpOnlyCookies="true" requireSSL="true" />
    
    <!-- Custom errors - don't expose details -->
    <customErrors mode="On" defaultRedirect="~/Error.aspx">
        <error statusCode="404" redirect="~/NotFound.aspx"/>
        <error statusCode="500" redirect="~/Error.aspx"/>
    </customErrors>
    
    <!-- Compilation - disable debug in production -->
    <compilation debug="false" />
</system.web>

<system.webServer>
    <!-- Remove server header -->
    <security>
        <requestFiltering removeServerHeader="true" />
    </security>
    
    <!-- Add security headers -->
    <httpProtocol>
        <customHeaders>
            <remove name="X-Powered-By" />
            <add name="X-Frame-Options" value="SAMEORIGIN" />
            <add name="X-Content-Type-Options" value="nosniff" />
            <add name="X-XSS-Protection" value="1; mode=block" />
        </customHeaders>
    </httpProtocol>
</system.webServer>
```

---

## Action Items

1. **IMMEDIATE:** Delete `LoginDetails.txt` from server
2. **HIGH:** Deploy fixed VB files
3. **HIGH:** Update Web.config with security settings
4. **MEDIUM:** Create Error.aspx page for secure error handling
5. **LOW:** Review other pages for similar patterns

---

## Testing Checklist

- [ ] Verify Home page loads sliders and news correctly
- [ ] Test FAQ filtering with category dropdown
- [ ] Test Customer Service Centers map and filters
- [ ] Test newsletter subscription
- [ ] Verify security headers in browser dev tools
- [ ] Test error page displays (don't expose details)
- [ ] Attempt SQL injection on all fixed endpoints
- [ ] Verify XSS protection in map info windows
