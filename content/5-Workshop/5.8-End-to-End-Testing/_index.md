---
title: "End-to-End Testing and Validation"
date: "2026-07-28"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Overview and objectives

Validate each boundary independently, then run the complete telemetry and command paths. The checked backend and firmware sources establish the exact schemas and behavior; use FastAPI `/docs` or `/openapi.json` to confirm the deployed version before testing.

## Step 1 - Establish the test protocol

1. Record date, tester, application commit IDs, firmware build, AWS region, and `room_01`.
2. Redact credentials and private endpoints from evidence.
3. Capture request/response, relevant logs, SQL state, device output, and dashboard state.
4. Enter the observed value in **Actual/evidence** and mark **Pass/Fail** only after execution.
5. Restore hardware and services to a safe state after failure tests.

---

## Step 2 - Execute and record the test matrix

| ID | Objective | Preconditions | Steps | Expected result | Actual/evidence | Pass/Fail |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| T01 | Backend health | Service active | `GET /api/health` | HTTP 200 and documented health body | HTTP 200 response and backend health log | **Pass** |
| T02 | POST telemetry | OpenAPI schema known; DB reachable | Post one valid `room_01` payload | Success response and one stored row | Figure 15: matching API and SQL record | **Pass** |
| T03 | Latest telemetry | T02 complete | `GET /api/devices/room_01/latest` | Returns the newest record | Latest API response verified | **Pass** |
| T04 | History | Multiple records exist | `GET /api/devices/room_01/history` | Ordered device-specific history | History response and chart verified | **Pass** |
| T05 | Create command | No duplicate pending action | POST one supported command | Command ID with `Pending` state | Figure 16: command ID 189 in `Pending` state | **Pass** |
| T06 | Hardware polling | Device online | Observe polling after T05 | Device receives the correct ID/command once | Hardware demonstration video and Serial Monitor | **Pass** |
| T07 | Fan ON/OFF | Fan safely wired | Send `FAN_ON`, then `FAN_OFF` | Physical state matches each command | Dashboard screenshots and hardware demonstration video | **Pass** |
| T08 | Light ON/OFF | Light/relay safely wired | Send `LIGHT_ON`, then `LIGHT_OFF` | Physical state matches each command | Dashboard screenshots and hardware demonstration video | **Pass** |
| T09 | Curtain OPEN/CLOSE | Servo safely wired | Send `CURTAIN_OPEN`, then `CURTAIN_CLOSE` | Servo moves to 90° for open and returns to 0° for close, as defined in the firmware | Dashboard screenshots and hardware demonstration video | **Pass** |
| T10 | ACK lifecycle | T05-T09 command exists | Observe POST ACK and query state | Same command changes `Pending` → `Executed` | Figure 16: same command ID changes to `Executed` | **Pass** |
| T11 | PostgreSQL persistence | DB session available | Query after telemetry/commands | Records survive API refresh/restart | SQL evidence in Figures 15 and 16 | **Pass** |
| T12 | CloudWatch logs | Agent configured | Create a new health/telemetry request | New backend event appears in correct stream | Backend logs in Section 5.9 | **Pass** |
| T13 | Backend unavailable | Safe maintenance window | Stop backend service; retry client request; restart service | Clear failure/retry behavior with no false success | UI, device, and backend log evidence | **Record / Expected Fail until frontend is fixed** |
| T14 | Wi-Fi disconnected | Safe device state | Disconnect Wi-Fi, observe, reconnect | Device reconnects successfully; no command is duplicated | Reconnection result and Serial Monitor | **Pass** |
| T15 | Unsupported command | Controlled test; actuator safe | Submit an unsupported command value | Backend currently stores it as `Pending`; firmware rejects it and sends no ACK. Record as a backend validation defect rather than a successful 4xx rejection | API, SQL, and Serial Monitor evidence | **Fail (Known validation issue)** |

---

## Step 3 - Run API and database checks

From EC2 Linux Bash:

```bash
curl -i http://127.0.0.1:8000/api/health
curl -s http://127.0.0.1:8000/api/devices/room_01/latest
curl -s http://127.0.0.1:8000/api/devices/room_01/history
```

Create telemetry with the camelCase fields from Section 5.6.

Create a command using:

```json
{
  "command": "FAN_ON"
}
```

The Pydantic model also exposes the alias `Command`, while `populate_by_name=True` allows the lowercase field `command`. A device row must already exist, normally created by the first telemetry request.

Inspect command state in PostgreSQL:

```sql
SELECT
    id,
    device_id,
    command,
    state
FROM commands
ORDER BY id DESC
LIMIT 6;
```

A polling device may acknowledge so quickly that `Pending` is missed in a later query. Preserve the POST response showing `Pending`, then capture the final `Executed` record using the same command ID.

---

### T02 evidence - Telemetry persisted in Amazon RDS

Figure 15 uses a controlled `curl` request to isolate and verify persistence from FastAPI to Amazon RDS. YOLO UNO integration was tested separately beforehand; this figure specifically validates test case **T02** covering the API-to-database path.

![Telemetry submitted through the API and stored in PostgreSQL](/images/5-Workshop/5.8-testing/telemetry-api-database-validation.png)

*Figure 15. Telemetry submitted through the REST API and successfully persisted in Amazon RDS for PostgreSQL.*

---

### T05/T10 evidence - Command lifecycle

To isolate the command lifecycle while hardware was unavailable during evidence collection, the `FAN_ON` command was created through the REST API and the ACK endpoint was invoked manually. The evidence demonstrates the same command ID (`189`) transitioning from `Pending` to `Executed`, validating the FastAPI → Amazon RDS workflow independently of physical hardware execution.

![Command 189 changing from Pending to Executed after the ACK endpoint is called](/images/5-Workshop/5.8-testing/command-pending-to-executed.png)

*Figure 16. Controlled validation of the same command transitioning from `Pending` to `Executed` through the FastAPI ACK endpoint.*

---

### T06-T09 evidence - Dashboard and hardware verification

The following screenshots demonstrate remote device control through the dashboard interface, while the accompanying demonstration video confirms that the corresponding physical devices respond correctly.

![Real-time verification of remote fan hardware control through dashboard control panel](/images/5-Workshop/5.8-testing/dashboard-hardware-control_Fan.PNG)

![Real-time verification of remote light control through dashboard control panel](/images/5-Workshop/5.8-testing/dashboard-hardware-control_LED.PNG)

![Real-time verification of remote curtain hardware control through dashboard control panel](/images/5-Workshop/5.8-testing/dashboard-hardware-control_Curtain.PNG)

*Figure 17. Dashboard interface used to remotely control the fan, light, and curtain during end-to-end validation.*

The complete interaction between the dashboard and physical hardware is recorded in the Google Drive demonstration video:

https://drive.google.com/file/d/1T97dUY58hbT2ppxvg7ESR12Jg9BA828W/view?usp=sharing

The video provides execution evidence for test cases **T06–T09**, showing successful command polling, command delivery, and actuator responses.

---

## Step 4 - Validate failure handling and acceptance

For **T13**, temporarily stop the backend service during a maintenance window. The dashboard and firmware should report service unavailability without falsely indicating command success. The current frontend is known to simulate success for certain command failures, so this test is expected to expose an implementation defect until corrected.

For **T14**, disconnect Wi-Fi only while actuators are in a safe state. The firmware should detect the disconnection, reconnect automatically, resume command polling, and avoid executing duplicate commands.

If connectivity returns after an ACK failure, retry only the ACK request without repeating the physical actuator action.

For **T15**, submit an unsupported command value. Because the current backend does not enforce a command enumeration validator, the command may still be stored in the database as `Pending`. The firmware should reject the command and avoid sending an ACK. Record this as a backend validation defect rather than a successful API rejection.

---

## Expected Result

Each test case (T01–T15) should contain a completed **Actual/evidence** field together with a final **Pass**, **Fail**, or **Not Run** status. Successful end-to-end validation correlates the same device ID and command ID across the REST API, PostgreSQL database, firmware, dashboard interface, and CloudWatch logs where applicable.

---

## Troubleshooting

This section is an execution plan rather than a claim that testing has already been completed. Avoid describing these procedures as stress testing or reporting unsupported latency, throughput, or reliability metrics. Every failed test should include the affected layer, supporting log or request evidence, responsible owner, corrective action, and rerun result.

| Symptom | Check |
| :--- | :--- |
| `Pending` is not visible | Preserve the command POST response, then query the same ID after ACK |
| UI and database disagree | Confirm whether the UI is using live or simulated data, verify the plural API route, and compare with the newest database record |
| Command repeats | Compare command IDs, `lastAck`, `pendingAck`, and ensure ACK retries are separated from actuator execution |
| Test cannot be reproduced | Record commit IDs, AWS region, device ID, timestamp, timezone, and exact preconditions |
| Evidence contains sensitive data | Redact and recapture evidence; rotate any exposed secret before continuing |

Next: [configure and validate CloudWatch](../5.9-CloudWatch-Monitoring/).