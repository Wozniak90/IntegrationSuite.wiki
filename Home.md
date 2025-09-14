# Lesson 1 — Minimal iFlow (HTTP Inbound → JSON transform → HTTP Outbound mock)

> Mentor style: hands-on first, then patterns and ops. All content below is ready to paste into a `.md` file.

---

## Architecture (incl. error handling)

```pgsql

Client (Postman)
   |
   v  (Basic Auth to start; can swap to OAuth later)
[HTTP Sender]
   |
   v
[Content Modifier]  -- set headers/props + sample payload defaults
   |
   v
[Groovy Script]     -- tiny JSON transform (add correlationId, map fields)
   |
   v
[HTTP Receiver] ---> https://api.mock.local/echo (OAuth2 Client Credentials via Security Material)
   |
   v
[Response]          -- passthrough the mock API response
   |
   v
[Exception Subprocess]
   +--> [Groovy Logger]  -- log headers/body, set error structure
   +--> [Return Error]   -- 500 + JSON error payload
```


---

## Implementation plan (BTP Web UI only)

1. **Create Integration Package** → `Learning_Demos` → Add Integration Flow `Demo_HelloWorld_HTTP2REST`.
    
2. **Sender**: Add **HTTP** adapter
    
    - Address: `/demo/hello`
    - Authorization: _User Role_ (for now)
    - Allowed Methods: `POST`
        
3. **Content Modifier** (Message Header & Exchange Properties)
    
    - Header: `Accept = application/json`
    - Property: `targetBaseUrl = https://api.mock.local` _(externalize as parameter)_
        
4. **Groovy Script**: `TransformPayload.groovy` (below).
    
5. **Receiver**: **HTTP** adapter
    
    - Method: `POST`
    - Address: `${property.targetBaseUrl}/echo`
    - Authentication: **OAuth2 Client Credentials** → Credential Name: `oauth_mockapi_cc` (create in **Monitor → Security Material**).
    - TLS: default (import trust if the mock uses a custom CA).
        
6. **Connect** steps with a **Request-Reply**.
    
7. **Exception Subprocess** (Start: _Process Exception_)
    
    - Script: `LogAndShapeError.groovy` (below)
    - End with **Return** (HTTP status 500).
        
8. **Externalized Parameters** (iFlow → _Configure_)
    
    - `targetBaseUrl` = `https://api.mock.local`
    - `timeoutMillis` = `30000`
        
9. **Deploy** the iFlow.
    

---

## Code / config snippets

### `TransformPayload.groovy`

```groovy
import com.sap.gateway.ip.core.customdev.util.Message
import groovy.json.*

Message processData(Message message) {
    def body = message.getBody(String)
    def inJson = new JsonSlurper().parseText(body ?: '{}')

    def corrId = (message.getHeader('SAP_MessageProcessingLogID') ?: UUID.randomUUID().toString())
    def outJson = [
        correlationId: corrId,
        timestamp    : new Date().format("yyyy-MM-dd'T'HH:mm:ssXXX"),
        data         : [
            greeting : inJson?.name ? "Hello, ${inJson.name}!" : "Hello, world!",
            echo     : inJson
        ]
    ]
    message.setBody(new JsonBuilder(outJson).toPrettyString())
    message.setHeader('Content-Type', 'application/json')
    return message
}

```

### `LogAndShapeError.groovy` (Exception Subprocess)

```groovy
import com.sap.gateway.ip.core.customdev.util.Message
import groovy.json.*

Message processData(Message message) {
    def ex = message.getException() ?: new Exception("Unknown error")
    def logPayload = [
        error   : ex.getClass().getSimpleName(),
        message : ex.message,
        headers : message.getHeaders(),
    ]
    messageLog?.addAttachmentAsString(
        "error.json",
        new JsonBuilder(logPayload).toPrettyString(),
        "application/json"
    )

    def out = [
        status : "ERROR",
        reason : ex.message,
        hint   : "Check Message Monitor trace & receiver endpoint."
    ]
    message.setBody(new JsonBuilder(out).toPrettyString())
    message.setHeader('Content-Type','application/json')
    message.setHeader('CamelHttpResponseCode', 500)
    return message
}

```

### Security Material (Receiver OAuth2 CC)

- **Monitor → Security Material → OAuth2 Client Credentials**
    
    - Name: `oauth_mockapi_cc`
    - Token Service URL: `https://auth.mock.local/oauth/token`
    - Client ID / Secret: store here (never in iFlow)
    - Scopes: `api.read` (if required)
        
- **Keystore/Trust**: import receiver CA if non-public; assign to receiver channel as needed.
    

---

## How to test (Postman + CPI Monitor)

1. **Get the iFlow endpoint**  
    _Monitor → Integrations & APIs → Manage Integration Content_ → select `Demo_HelloWorld_HTTP2REST` → copy **Endpoint URL**.
    
2. **Postman request**
    
    - Method: `POST`
    - URL: `<iflow-endpoint>/demo/hello`
    - Auth: **Basic** (CPI runtime user/service instance)
    - Headers: `Content-Type: application/json`
    - Body:
        
```json
        { "name": "Ada" }
```
        
3. **Expected success (200)**
    
```json
    {   "correlationId": "<guid>",   "timestamp": "2025-09-14T08:31:00+02:00",   "data": { "greeting": "Hello, Ada!", "echo": { "name": "Ada" } } }
```
    
4. **Negative test**  
    Change runtime parameter `targetBaseUrl` to `https://api.mock.local.invalid` → expect **500** with JSON error payload shaped by `LogAndShapeError.groovy`.
    
5. **Monitoring**
    
    - _Monitor → Message Monitoring_ → filter by iFlow name
    - Set **Trace = Debug** to see payloads
    - Check **Attachments** for `error.json` when the exception subprocess triggers.
        

---

## Monitoring & KPIs

- **Throughput**: msgs/min trend in Message Monitoring.
- **Latency**: end-to-end processing time; watch receiver timeouts.
- **Errors/Retry**: handle via Exception Subprocess; consider receiver **Redelivery**.
- **Correlation**: `SAP_MessageProcessingLogID` exposed in payload & logs.
    

---

## Security notes

- **No secrets in flows**: use **Security Material** and **Keystore**; reference by name.
- **TLS**: import receiver CA if needed.
- **Inbound auth**: start with Basic; for production, place the flow behind **API Management** (OAuth2 or API Key + quota).
- **GDPR**: examples avoid PII; mask if you add any later.
- **SOAP variant**: add WS-Security (UsernameToken or Sign/Encrypt) at SOAP receiver if switching patterns.
    

---

## README (copy into a separate `README.md` if desired)

```markdown
# Demo_HelloWorld_HTTP2REST

## Purpose
Minimal CPI flow to accept JSON, perform a small transform, and call an external REST API with OAuth2 Client Credentials.

## How to Run
1. Deploy the iFlow.
2. POST to `<iflow-endpoint>/demo/hello` with JSON `{ "name": "Ada" }` and Basic Auth.
3. View results in Message Monitoring; set Trace=Debug for payloads.

## Parameters
- `targetBaseUrl` (default `https://api.mock.local`)
- `timeoutMillis` (default `30000`)

## Security
- Receiver OAuth2 CC credential: `oauth_mockapi_cc`
- No secrets in artifacts; use Security Material & Keystore.

## Troubleshooting
- 401 inbound → check CPI user/role.
- 401 receiver → check OAuth2 credential or scope.
- TLS errors → import receiver CA into Keystore.

```

---

## Proposed customer document outline (for a `.docx`, written here in Markdown)

- **1. Executive Summary** – Objective, Scope, Non-functional requirements
- **2. Architecture Overview** – Diagram, Data flow, Security
- **3. iFlow Design** – Components, Externalized Parameters, Error Handling
- **4. Security** – AuthN/Z, Certificates, Secrets Management
- **5. Operations** – Monitoring, KPIs, Alerting, Runbooks
- **6. Testing** – Test cases, Postman collection, Negative tests
- **7. Performance** – Timeouts, Retry strategy, Scalability (incl. JMS)
- **8. Change & Release** – Transport, Versioning
- **9. Appendices** – Mappings, Sample payloads, Config screenshots
    

---

## Open questions (pick one and I’ll tailor next steps)

1. Switch to **HTTP→SOAP** with WS-Security next?
2. Put **API Management** in front (API Key + Quota + OAuth)?
3. Extend to **async** pattern (JMS + Event Mesh) for production-grade flow?