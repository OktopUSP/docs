---
description: >-
  Automate your workflow with tasks based on events, jobs, schedules, and more.
  Limitless capabilities with custom resources to fit your needs.
cover: >-
  https://images.unsplash.com/photo-1515879218367-8466d910aaa4?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHwxfHxjb2RlfGVufDB8fHx8MTczMjI5NjY0OXww&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Scripts

## Introduction

Code is wrritten in **Lua**, which is a lightweight, high-level programming language designed for embedded use, known for its simplicity and efficiency. Created in Brazil in 1993, it features dynamic typing, first-class functions, and a powerful table data structure, making it versatile for various applications. Lua is widely used in game development for scripting game logic, as well as in embedded systems and applications due to its **extensibility and small footprint**, allowing developers to easily integrate it with other languages and platforms.

[LUA 5.1 Manual](https://www.lua.org/manual/5.1/)&#x20;

### How It Works

To extend Oktopus capabilities and adress the most diverse possible use cases we opted to use a scripting language on top of the actual code, so the [gopher-lua](https://github.com/yuin/gopher-lua) library provides Go APIs that allows to easily embed LUA scripts to Go programs.

The Go software can interact to the LUA script and vice-versa. That way, it's possible to pass functions, parameters and events through both USP Controller/ACS and the user created automations.

### Core Concepts

A "custom function", is as a function called from LUA which translates to a Go function that can interact with NATS, MongoDB, USP Controller, TR-069 ACS and all the other components of the software stack.

<figure><img src="../../.gitbook/assets/lua-interaction.png" alt=""><figcaption><p>Diagram of Lua Scripts</p></figcaption></figure>

The "custom functions" will be detailed above in the next topics as just "functions" and separated into domain areas. We hope to provide usefull examples, and the limitation is on each person creativity.&#x20;

### Event listener concurrency

[listen\_to\_cwmp\_event()](scripts.md#listen_to_cwmp_event), [listen\_to\_usp\_event()](scripts.md#listen_to_usp_event) and [listen\_to\_new\_device()](scripts.md#listen_to_new_device) are _listeners_: they subscribe to a stream of events and run your callback once per event. How a listener processes events concurrently matters when you write the script.

Each unit of parallelism is a **fully isolated Lua VM** running its own copy of the script. When a listener asks for parallelism `N`, Oktopus starts `N` independent VMs and load-balances incoming events across them — every event is handled by exactly one VM, and each VM handles one event at a time. The VMs never share Lua state with each other.

What that means for your script:

* **Top-level code runs once per VM.** Keep the top level to declaring constants and functions and the `listen_to_*` call itself. Real work done at the top level (an `http_request()`, a `print`, initialising a counter) happens `N` times.
* **Callbacks cannot share mutable Lua state.** A table or variable that a callback updates is local to one VM, not shared across the pool. Persist anything that must be shared through an external system ([http\_request()](scripts.md#http_request) to your own API, the device database, a [service instance](services.md#service-instances)).
* **Parallelism is a hard resource limit.** Each VM is a real interpreter with its own memory. The requested value is capped by the `MAX_LISTENER_PARALLELISM` setting (default `64`); larger requests are clamped and a warning is logged.
* Running more than one instance of the scripts service is safe — the instances share one pool per listener and balance events between them.

### Devices on TR-069 and TR-369

A CPE is **one device** in Oktopus, whether it connects over TR-069 (CWMP), TR-369 (USP) or both at the same time (_dual-stack_). Each device has three identifiers:

| Field             | What it is                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------ |
| `sn`              | The device key: the serial number the ACS knows the CPE by, or the serial number reported over USP for a TR-369-only CPE |
| `sn_v2`           | The serial number the CPE reports (over USP, or the same as `sn`)                                            |
| `usp_endpoint_id` | The USP Agent Endpoint ID (e.g. `os::012345-ABC`); empty for a TR-069-only CPE                                |

**Every function that takes a device identifier accepts any of the three.** Each protocol is still addressed with its own identifier behind the scenes: [send\_cwmp\_message()](scripts.md#send_cwmp_message) talks to the ACS with the serial number and [send\_usp\_message()](scripts.md#send_usp_message) talks to the agent with the Endpoint ID, whatever identifier the script passes.

{% hint style="warning" %}
Don't use `sn` where the protocol needs the Endpoint ID. Values written to the CPE that carry the Endpoint ID — such as the MQTT topics `oktopus/usp/v1/agent/<id>`, `oktopus/usp/v1/notify/<id>` and `oktopus/usp/v1/bulkdata/<id>` — must use `usp_endpoint_id`. Before the dual-stack release `sn` held the Endpoint ID for TR-369 devices; it now holds the serial number.
{% endhint %}

Every device table returned by the functions also tells which protocols the CPE has and which ones are online:

| Field                | Type    | Meaning                                                                                                                        |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `status`             | integer | The device as a whole: `2` (online) when at least one of its connections is online                                            |
| `protocol`           | string  | `"tr069"`, `"tr369"` or `"dual-stack"`                                                                                         |
| `cwmp`               | boolean | The CPE is known to the ACS (TR-069), even if that connection is down right now                                                 |
| `usp`                | boolean | The CPE is known over TR-369, even if that connection is down right now                                                         |
| `cwmp_online`        | boolean | The TR-069 connection is online                                                                                                |
| `usp_online`         | boolean | The TR-369 connection is online                                                                                                |
| `preferred_protocol` | string  | The protocol to talk to the CPE with: `"usp"` when TR-369 is online, otherwise `"cwmp"` when the ACS knows the CPE, otherwise `"usp"` |

To check whether a message can reach the CPE right now, use `usp_online` / `cwmp_online`, not `usp` / `cwmp`:

```lua
local device = get_device("S240Y00000002")
if type(device) ~= "table" then
    print("device not found")
elseif device.usp_online then
    -- TR-369 is up: talk USP; topics carry the Endpoint ID
    print("notify topic: oktopus/usp/v1/notify/" .. device.usp_endpoint_id)
elseif device.cwmp_online then
    -- TR-369 is down (or the CPE is TR-069 only): use send_cwmp_message()
    print("using TR-069 for " .. device.sn)
elseif device.cwmp then
    -- no connection is up: send_cwmp_async_message() delivers on the next Inform
    print("queueing for the next TR-069 session of " .. device.sn)
end
```

## Functions

### send\_usp\_message()

#### Params:

1.  Device identifier \[string]

    Serial number, `sn_v2` or USP Agent Endpoint ID of the CPE (see [Devices on TR-069 and TR-369](scripts.md#devices-on-tr-069-and-tr-369)). The message is sent to the CPE's Endpoint ID; the TR-369 connection must be online (`usp_online`).
2.  JSON payload \[string]

    Request body to be sent to the CPE.\
    Current supported bodies are : \
    \- Get\
    \- Set\
    \- Add\
    \- Delete\
    \- Operate

Return:

* If the usp message generates an error:

```json
{
    "error_message": "error to set param test.software",
    "error_code: "500"
}
```

* In the case of a successful transaction each key of the _table_ will correspond to one of the parameters requested in the payload.

Example:

{% tabs %}
{% tab title="Get" %}
```lua
local uspMsg = [[
{
    "header": {
        "msg_id": "b7dc38ea-aefb-4761-aa55-edaa97adb2f0",
        "msg_type": 1
    },
    "body": {
        "request": {
            "get": {
                "paramPaths": [
                    "Device.STOMP."
                ],
                "maxDepth": 2
            }
        }
    }
}
]]

local serial_number = "oktopus-0-stomp"

local uspMessageResult = send_usp_message(serial_number, uspMsg)
if uspMessageResult["error_message"] ~= nil then
    print("SN: " .. serial_number .. " | Error Message: " .. uspMessageResult["error_message"] .. " | Code: " .. uspMessageResult["error_code"])
else
    for key, value in pairs(uspMessageResult) do
      print(key .. ": " .. value)
    end
end
```


{% endtab %}

{% tab title="Set" %}
```lua
local uspMsg = [[
{
    "header": {
        "msg_id": "b7dc38ea-aefb-4761-aa55-edaa97adb2f0",
        "msg_type": 4
    },
    "body": {
        "request": {
            "set": {
                "allow_partial":true,
                "update_objs":[
                    {
                        "obj_path":"Device.LocalAgent.",
                        "param_settings":[
                            {
                            "param":"X_VANTIVA-COM_PreConnectTimeout",
                            "value": "55",
                            "required":true
                            }
                        ]
                    }
                ]
            }
        }
    }
}
]]

local serial_number = "oktopus-0-stomp"

local uspMessageResult = send_usp_message(serial_number, uspMsg)
if uspMessageResult["error_message"] ~= nil then
    print("SN: " .. serial_number .. " | Error Message: " .. uspMessageResult["error_message"] .. " | Code: " .. uspMessageResult["error_code"])
else
    for key, value in pairs(uspMessageResult) do
      print(key .. ": " .. value)
    end
end
```


{% endtab %}

{% tab title="Delete" %}
Deletes the subscriptions of the device, except the ones the platform keeps on it (see [Subscriptions kept by the platform](scripts.md#subscriptions-kept-by-the-platform)).

```lua
local uspMsg = [[
{
    "header": {
        "msg_id": "b7dc38ea-aefb-4761-aa55-edaa97adb2f0",
        "msg_type": 10
    },
    "body": {
        "request": {
            "delete": {
                "allow_partial": true,
                "obj_paths": [
                    "Device.LocalAgent.Subscription.[ID!=\"oktopus-extra-fields\"&&ID!=\"oktopus-operation-complete\"&&ID!=\"oktopus-boot\"]."
                ]
            }
        }
    }
}
]]

local serial_number = "oktopus-0-mqtt"

local uspMessageResult = send_usp_message(serial_number, uspMsg)
if uspMessageResult["error_message"] ~= nil then
    print("SN: " .. serial_number .. " | Error Message: " .. uspMessageResult["error_message"] .. " | Code: " .. uspMessageResult["error_code"])
else
    for key, _ in pairs(uspMessageResult) do
      print(key)
    end
end
```
{% endtab %}

{% tab title="Add" %}
```lua
local uspMsg =[[
{
    "header": {
        "msg_id": "b7dc38ea-aefb-4761-aa55-edaa97adb2f0",
        "msg_type": 8
    },
    "body": {
        "request": {
            "add": {
                "allow_partial": true,
                "create_objs": [
                    {
                        "obj_path": "Device.LocalAgent.Subscription.",
                        "param_settings": [
                            {
                                "param": "NotifType",
                                "value": "OperationComplete",
                                "required": true
                            },
                            {
                                "param": "Persistent",
                                "value": "1",
                                "required": true
                            },
                            {
                                "param": "ReferenceList",
                                "value": "Device.IP.Diagnostics.DownloadDiagnostics(),Device.IP.Diagnostics.UploadDiagnostics()",
                                "required": true
                            },
                            {
                                "param": "NotifRetry",
                                "value": "0",
                                "required": true
                            },
                            {
                                "param": "Enable",
                                "value": "1",
                                "required": true
                            },
                          	{
                                "param": "Recipient",
                                "value": "Device.LocalAgent.Controller.1",
                                "required": true
                            }
                        ]
                    }
                ]
            }
        }
    }
}
]]

local serial_number = "oktopus-0-mqtt"

local uspMessageResult = send_usp_message(serial_number, uspMsg)
if uspMessageResult["error_message"] ~= nil then
    print("SN: " .. serial_number .. " | Error Message: " .. uspMessageResult["error_message"] .. " | Code: " .. uspMessageResult["error_code"])
else
    for key, _ in pairs(uspMessageResult) do
      print(key)
    end
end
```
{% endtab %}
{% endtabs %}

### send\_cwmp\_message()

#### Params:

1.  Device identifier \[string]

    Serial number, `sn_v2` or USP Agent Endpoint ID of the CPE (see [Devices on TR-069 and TR-369](scripts.md#devices-on-tr-069-and-tr-369)). The RPC is sent to the ACS with the serial number the ACS knows the CPE by, so a dual-stack CPE can be addressed by its Endpoint ID too.
2.  XML payload \[string]

    Request body to be sent to the CPE.
3.  Message Type \[integer]

    CWMP message type. \
    0 = getParameterValues\
    1 = setParameterValues\
    2 = addObject\
    3 = deleteObject\
    4 = getParameterNames\
    6 = reboot

Return:

The data returned depends on the TR-069 message type:

* If the CWMP message generates an error:

```json
{
    "error_message": "error to set param test.software",
    "error_code: "500"
}
```

* If it is a read or add operation the function will return a _table_.&#x20;
* If it is a delete or set operation the data returned will be a _boolean_ indicating if the result was a success or failure.
* If it is a reboot operation the data returned will be `true` once the CPE has accepted the Reboot, which it answers right away and restarts afterwards (so it does not mean the CPE is back yet). A CWMP fault from the CPE, or any other answer, comes back as the error _table_ above.

Example:

{% tabs %}
{% tab title="GetParameterValues" %}
<pre class="language-lua"><code class="lang-lua">local getParameterValuesType = 0

local xmlContentGet = [[
&#x3C;?xml version="1.0" encoding="UTF-8"?>
&#x3C;soap:Envelope xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:dslforum-org:cwmp-1-0" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:schemaLocation="urn:dslforum-org:cwmp-1-0 ..\schemas\wt121.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  &#x3C;soap:Header/>
  &#x3C;soap:Body soap:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
    &#x3C;cwmp:GetParameterValues>
      &#x3C;ParameterNames>
        &#x3C;string>InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.&#x3C;/string>
       &#x3C;/ParameterNames>
    &#x3C;/cwmp:GetParameterValues>
  &#x3C;/soap:Body>
&#x3C;/soap:Envelope>
]]
local serial_number = "HUAWNFYC-35454645"

<strong>local getTest = send_cwmp_message(serial_number, xmlContentGet, getParameterValuesType)
</strong>if getTest["error_message"] ~= nil then
   print("SN: " .. serial_number .. " | Error Message: " .. getTest["error_message"] .. " | Code: " .. getTest["error_code"])
else
  for key, value in pairs(getTest) do
    print(key .. ": " .. value)
  end
end
</code></pre>
{% endtab %}

{% tab title="AddObject" %}
<pre class="language-lua"><code class="lang-lua">local addObjectType = 2

<strong>local xmlContentAdd = [[
</strong>&#x3C;?xml version="1.0" encoding="UTF-8"?>
&#x3C;soap:Envelope xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:dslforum-org:cwmp-1-0" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:schemaLocation="urn:dslforum-org:cwmp-1-0 ..\schemas\wt121.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  &#x3C;soap:Header/>
  &#x3C;soap:Body soap:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
    &#x3C;cwmp:AddObject>
      &#x3C;ObjectName>InternetGatewayDevice.LANDevice.1.WLANConfiguration.&#x3C;/ObjectName>
      &#x3C;ParameterKey>&#x3C;/ParameterKey>
    &#x3C;/cwmp:AddObject>
  &#x3C;/soap:Body>
&#x3C;/soap:Envelope>
]]
local serial_number = "HUAWNFYC-OPA123-0"

local addTest = send_cwmp_message(serial_number, xmlContentAdd, addObjectType)
if addTest["error_message"] ~= nil then
    print("SN: " .. serial_number .. " | Error Message: " .. addTest["error_message"] .. " | Code: " .. addTest["error_code"])
 else
    print("instance_number: " .. addTest.instance_number)
    print("status: " .. addTest.status)
end
</code></pre>
{% endtab %}

{% tab title="SetParameterValues" %}
```lua
local setParameterValuesType = 1

local xmlContentSet = [[
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:dslforum-org:cwmp-1-0" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:schemaLocation="urn:dslforum-org:cwmp-1-0 ..\schemas\wt121.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <soap:Header/>
  <soap:Body soap:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
    <cwmp:SetParameterValues>
      <ParameterList>
        <ParameterValueStruct>
          <Name>InternetGatewayDevice.LANDevice.1.WLANConfiguration.1.Enable</Name>
          <Value>1</Value>
        </ParameterValueStruct>
      </ParameterList>
    </cwmp:SetParameterValues>
  </soap:Body>
</soap:Envelope>
]]
local serial_number = "HUAWNFYC-35454645"

local setTest = send_cwmp_message(serial_number, xmlContentSet, setParameterValuesType)
if type(setTest) == "table" then
   print("SN: " .. serial_number .. " | Error Message: " .. setTest["error_message"] .. " | Code: " .. setTest["error_code"])
else
  print("SetParameterValues worked")
end
```
{% endtab %}

{% tab title="DeleteObject" %}
```lua
local deleteObjectType = 3

local xmlContentDelete = [[
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:dslforum-org:cwmp-1-0" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:schemaLocation="urn:dslforum-org:cwmp-1-0 ..\schemas\wt121.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <soap:Header/>
  <soap:Body soap:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
    <cwmp:DeleteObject>
      <ObjectName>InternetGatewayDevice.LANDevice.1.WLANConfiguration.8.</ObjectName>
      <ParameterKey></ParameterKey>
    </cwmp:DeleteObject>
  </soap:Body>
</soap:Envelope>
]]
local serial_number = "HUAWNFYC-OPA123-0"

local deleteTest = send_cwmp_message(serial_number, xmlContentDelete, deleteObjectType)
if type(deleteTest) == "table" then
    print("SN: " .. serial_number .. " | Error Message: " .. deleteTest["error_message"] .. " | Code: " .. deleteTest["error_code"])
 else
   print("DeleteObject worked")
 end
```
{% endtab %}

{% tab title="GetParameterNames" %}
```lua
local getParameterNamesType = 4

local xmlContentGetParameterNames = [[<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:dslforum-org:cwmp-1-0" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:schemaLocation="urn:dslforum-org:cwmp-1-0 ..schemaswt121.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <soap:Header/>
  <soap:Body soap:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
    <cwmp:GetParameterNames>
      <ParameterPath>InternetGatewayDevice.LANDevice.1.WLANConfiguration.</ParameterPath>
      <NextLevel>1</NextLevel>
    </cwmp:GetParameterNames>
  </soap:Body>
</soap:Envelope>
]]
local serial_number = "HUAWNFYC-OPA123-0"

local getParameternames = send_cwmp_message(serial_number, xmlContentGetParameterNames, getParameterNamesType)
if getParameternames["error_message"] ~= nil then
    print("SN: " .. serial_number .. " | Error Message: " .. getParameternames["error_message"] .. " | Code: " .. getParameternames["error_code"])
 else
  for _, value in pairs(getParameternames) do
    print("Parameter Name" .. value)
  end
end
```
{% endtab %}

{% tab title="Reboot" %}
```lua
local rebootType = 6

local xmlContentReboot = [[<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:cwmp="urn:dslforum-org:cwmp-1-0">
  <soap:Header/>
  <soap:Body>
    <cwmp:Reboot>
      <CommandKey>oktopus</CommandKey>
    </cwmp:Reboot>
  </soap:Body>
</soap:Envelope>
]]
local serial_number = "HUAWNFYC-35454645"

local rebootTest = send_cwmp_message(serial_number, xmlContentReboot, rebootType)
if type(rebootTest) == "table" then
    print("SN: " .. serial_number .. " | Error Message: " .. rebootTest["error_message"] .. " | Code: " .. rebootTest["error_code"])
else
    print("Reboot accepted")
end
```
{% endtab %}
{% endtabs %}

### send\_cwmp\_async\_message()

Works the same way as the[ send\_cwmp\_message()](scripts.md#send_cwmp_message) function, but does not use the CWMP Connection Request mechanism, which means this RPC will only reach the CPE in the next Inform event of it. This allows to reach CPEs behind NAT, although it takes longer for the RPC to reach and be processed by the device.

### listen\_to\_cwmp\_event()

Listen to TR-069 events as defined in the standard.

#### Params:

1.  Event \[string] (optional)\
    Possible events:

    ```
    "0"- BOOTSTRAP
    "1"- BOOT
    "2"- PERIODIC
    "3"- SCHEDULED
    "4"- VALUE CHANGE
    "5"- KICKED
    "6"- CONNECTION REQUEST
    "7"- TRANSFER COMPLETE
    "8"- DIAGNOSTICS COMPLETE
    "9"- REQUEST DOWNLOAD
    "10"- AUTONOMOUS TRANSFER COMPLETE
    "11"- DU STATE CHANGE COMPLETE
    "12"- AUTONOMOUS DU STATE CHANGE COMPLETE
    ```

    If no value is set or the value is "\*", than it listens to all events.
2. Device identifier \[string] (optional)\
   Serial number, `sn_v2` or USP Agent Endpoint ID of the CPE. If it's not set or the value is "\*", then it listens to all CPEs event(s).
3. Callback function (required)
4. Parallelism \[integer] (optional)\
   Number of isolated Lua VMs the listener runs to process events concurrently. Defaults to `1` (one event at a time). Capped by the `MAX_LISTENER_PARALLELISM` setting (default `64`). See [Event listener concurrency](scripts.md#event-listener-concurrency).
5. Discard if processing \[boolean] (optional)\
   When `true`, an incoming event for a device that already has an event being processed (i.e. still running the callback, on any VM) is discarded instead of being handled. Useful to avoid piling up stale events for a slow or unresponsive device. Defaults to `false`.

Return:

```json
{
    "serial_number": "HUAWNFYC-35454645",
    "event": "0"
}
```

`serial_number` is the serial number the ACS knows the CPE by (the device `sn`).

Example:

```lua
function listen_to_cwmp_event_callback(cwmp_event)
    for key, value in pairs(cwmp_event) do
        print(key .. ": " .. tostring(value))
    end
end
listen_to_cwmp_event("*", "*", listen_to_cwmp_event_callback)
```

To process up to 10 events concurrently, and discard new events arriving for a device that's still being processed:

```lua
function listen_to_cwmp_event_callback(cwmp_event)
    for key, value in pairs(cwmp_event) do
        print(key .. ": " .. tostring(value))
    end
end
listen_to_cwmp_event("*", "*", listen_to_cwmp_event_callback, 10, true)
```

### listen\_to\_usp\_event()

Listen to TR-369 (USP) notifications sent by the devices: `OnBoardRequest`, `Event` and `ValueChange` notifications.

A device sends `OnBoardRequest` on its own, but it only sends an `Event` or a `ValueChange` it has a subscription for. For example, to receive `Boot!`, the device needs an entry in `Device.LocalAgent.Subscription.` with `NotifType` set to `Event` and `ReferenceList` set to `Device.Boot!`, which a script can create with [send\_usp\_message()](scripts.md#send_usp_message). To be told when a parameter changes, the entry has `NotifType` set to `ValueChange` and the parameter paths in `ReferenceList`.

The platform already keeps a `ValueChange` subscription on every TR-369 device for its WAN IPv4 address, IPv6 address and PPPoE user (see [Subscriptions kept by the platform](scripts.md#subscriptions-kept-by-the-platform)), so a script receives those changes without creating anything.

#### Params:

1.  Event \[string] (optional)\
    Possible events:

    ```
    "onboard"            - OnBoardRequest
    "event.<event_name>" - Event with that name, e.g. "event.Boot!", "event.Periodic!"
    "event.*"            - Any Event
    "valuechange"        - ValueChange of any subscribed parameter
    ```

    If no value is set or the value is "\*", than it listens to all of them, `ValueChange` included: the callback has to check `event` before reading `notify.event` or `notify.valueChange`, since each notification carries only one of them.
2. Device identifier \[string] (optional)\
   USP Agent Endpoint ID, serial number or `sn_v2` of the CPE. If it's not set or the value is "\*", then it listens to all devices event(s).
3. Callback function (required)
4. Parallelism \[integer] (optional)\
   Number of isolated Lua VMs the listener runs to process events concurrently, as for [listen\_to\_cwmp\_event()](scripts.md#listen_to_cwmp_event). Defaults to `1`. See [Event listener concurrency](scripts.md#event-listener-concurrency).
5. Discard if processing \[boolean] (optional)\
   When `true`, an incoming event for a device that already has an event being processed is discarded instead of being handled. Defaults to `false`.

Return:

`notify` is the USP Notify message as sent by the device, in JSON (protojson) format. `serial_number` is the USP Agent Endpoint ID of the device that sent it (its `usp_endpoint_id`).

```json
{
    "serial_number": "os::012345-ABC",
    "event": "event.Boot!",
    "notify": {
        "subscriptionId": "boot",
        "event": {
            "objPath": "Device.",
            "eventName": "Boot!",
            "params": {
                "Cause": "LocalReboot",
                "FirmwareUpdated": "false"
            }
        }
    }
}
```

A `ValueChange` carries the parameter that changed and its new value. `subscriptionId` is the ID of the subscription that caused it, `oktopus-extra-fields` for the one the platform keeps:

```json
{
    "serial_number": "os::012345-ABC",
    "event": "valuechange",
    "notify": {
        "subscriptionId": "oktopus-extra-fields",
        "valueChange": {
            "paramPath": "Device.IP.Interface.1.IPv4Address.1.IPAddress",
            "paramValue": "203.0.113.10"
        }
    }
}
```

Example:

```lua
function listen_to_usp_event_callback(usp_event)
    if usp_event.event == "onboard" then
        print("Device onboarded: " .. usp_event.serial_number)
    elseif usp_event.event == "valuechange" then
        local change = usp_event.notify.valueChange
        print("Device " .. usp_event.serial_number .. " changed " .. change.paramPath .. " to " .. change.paramValue)
    else
        print("Device " .. usp_event.serial_number .. " sent " .. usp_event.notify.event.eventName)
    end
end
listen_to_usp_event("*", "*", listen_to_usp_event_callback)
```

#### Subscriptions kept by the platform

The platform creates and maintains its own entries in `Device.LocalAgent.Subscription.` of the TR-369 devices. They are recognized by their `ID`:

| ID                           | NotifType           | Created                                                                 | Used for                                                                                |
| ---------------------------- | ------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `oktopus-extra-fields`       | `ValueChange`       | On every TR-369 device, after its WAN fields are read                   | Keeping the WAN IP, IPv6 and PPPoE user of the devices list up to date when they change |
| `oktopus-operation-complete` | `OperationComplete` | When a diagnostic runs on a model that only reports its result this way | Receiving the result of that diagnostic (ping, traceroute, speed test)                  |
| `oktopus-boot`               | `Event`             | On every TR-369 device, together with `oktopus-extra-fields`            | Knowing the device rebooted (`Device.Boot!`), for its reboot history                    |

A device whose data model lacks one of the WAN objects (no `Device.PPP.`, for example) gets `oktopus-extra-fields` with the references it accepts.

A script that manages subscriptions has to leave them alone:

* Don't delete every subscription with `Device.LocalAgent.Subscription.*.`. Delete the others with a search expression: `Device.LocalAgent.Subscription.[ID!="oktopus-extra-fields"&&ID!="oktopus-operation-complete"&&ID!="oktopus-boot"].`
* Don't set parameters on every subscription of the controller. Narrow the path to the ones the script owns, for example `Device.LocalAgent.Subscription.[Recipient+.EndpointID==proto::oktopus&&NotifType==OperationComplete].`
* Don't take "the device already has a subscription" as "the script's subscription exists". Look for the script's own, by its `ID` or `NotifType`.

An `oktopus-extra-fields` or `oktopus-boot` subscription that a script deleted or changed is created again within a day. Until then the device does not report the changes of its WAN, and the devices list only catches up on the next periodic reading; its reboots are still found from its uptime.

Because of `oktopus-boot`, a script that listens to `"event.Boot!"` or to every event receives the `Boot!` of all TR-369 devices without creating a subscription of its own.

### listen\_to\_qoe\_event()

Listen to the QoE (network quality) events of the script's organization. A QoE event is published whenever the health of a CPE metric, or of the whole organization, changes band, so a script can react to it, for example by sending a message with [notify()](scripts.md#notify).

#### Params:

1. Metric \[string] (optional)\
   One of `overall`, `ping`, `throughput`, `wifi_signal`, `hardware`, `channel_noise`, `pon`, `cellular`, `stability`, `interface_errors`. If no value is set or the value is "\*", it listens to all metrics.
2. Kind \[string] (optional)\
   CPE events: `degraded` (the metric dropped to poor or bad), `persistent` (still degraded after more evaluations) and `recovered`. Organization events: `network_degraded` and `network_recovered`. If no value is set or the value is "\*", it listens to all kinds.
3. Callback function (required)
4. Parallelism \[integer] (optional)\
   Number of isolated Lua VMs the listener runs to process events concurrently. Defaults to `1`. Capped by the `MAX_LISTENER_PARALLELISM` setting (default `64`). See [Event listener concurrency](scripts.md#event-listener-concurrency).
5. Discard if processing \[boolean] (optional)\
   When `true`, an event is discarded while another event of the same CPE (or, for organization events, of the same organization) is still being processed. Defaults to `false`.
6. Include simulated events \[boolean] (optional)\
   When `true`, the listener also receives the simulated events sent when a rule is tested in the AI Engineer page. Defaults to `false`.

Return:

The callback receives the event as a table. A CPE event:

```json
{
    "id": "qev_01JC8Z6Q4M3T",
    "scope": "device",
    "kind": "degraded",
    "metric": "hardware",
    "org": "66a0f1c2e4b0a1b2c3d4e5f6",
    "sn": "EX220-22F1A9",
    "device": {
        "vendor": "TP-Link",
        "model": "EX220",
        "firmware": "1.2.3",
        "protocol": "cwmp",
        "alias": ""
    },
    "score": 19,
    "previous_score": 72,
    "category": "bad",
    "previous_category": "good",
    "overall_score": 48,
    "consecutive": 1,
    "since": "2026-11-07T18:00:00Z",
    "inputs": {
        "cpuPercent": 94,
        "memoryPercent": 81
    },
    "origin": "scheduled",
    "evaluated_at": "2026-11-07T18:00:00Z"
}
```

An organization event has `scope` `network`, no `sn`, `device` or `inputs`, and a `network` table with `dimension` (`org` or `model_firmware`), `model`, `firmware`, `total`, `evaluated`, `bad_share` and `previous_bad_share`.

`inputs` only carries the values synapse had for that evaluation (e.g. `cpuPercent`, `memoryPercent`, `temperatureC`, `pingRttMs`, `pingLossPercent`, `downloadMbps`, `uploadMbps`, `wifiRssiDbm`, `noiseDbm`, `ponRxDbm`, `ponTxDbm`, `reboots`, `errorRatePercent`). `previous_score` is absent on the first evaluation, and `mock` is `true` on simulated events.

Example:

```lua
function on_qoe_event(event)
    print(event.sn .. " " .. event.metric .. " " .. event.kind .. " score " .. tostring(event.score))
end
listen_to_qoe_event("hardware", "degraded", on_qoe_event)
```

To handle up to 4 events at the same time and drop new events of a CPE that is still being handled:

```lua
listen_to_qoe_event("*", "*", on_qoe_event, 4, true)
```

### get\_device()

Get device attributes from any of its identifiers.

#### Params:

1.  Device identifier \[string]

    Serial number, `sn_v2` or USP Agent Endpoint ID of the CPE. All of them return the same device (see [Devices on TR-069 and TR-369](scripts.md#devices-on-tr-069-and-tr-369)).

Return:

If the CPE was not found in the database the function returns a boolean with false value. In case the CPE is found it returns a table with all attributes:

{% tabs %}
{% tab title="TR-069" %}
```json
{
    "sn": "HUAWNFYC-35454645",
    "sn_v2": "HUAWNFYC-35454645",
    "usp_endpoint_id": "",
    "model": "WS7001-40",
    "vendor": "Huawei Technologies Co., Ltd.",
    "version": "",
    "product_class": "Huawei",
    "alias": "",
    "status": 2,
    "protocol": "tr069",
    "cwmp": true,
    "usp": false,
    "cwmp_online": true,
    "usp_online": false,
    "preferred_protocol": "cwmp",
    "data_model": "TR-098"
}
```
{% endtab %}

{% tab title="Dual-stack" %}
```json
{
    "sn": "S240Y00000001",
    "sn_v2": "S240Y00000001",
    "usp_endpoint_id": "os::AABBCC-S240Y00000001",
    "model": "EX5601-T0",
    "vendor": "Zyxel",
    "version": "V5.70(ACDZ.6.2)C0",
    "product_class": "EX5601-T0",
    "alias": "",
    "status": 2,
    "protocol": "dual-stack",
    "cwmp": true,
    "usp": true,
    "cwmp_online": false,
    "usp_online": true,
    "preferred_protocol": "usp",
    "data_model": "TR-181"
}
```
{% endtab %}
{% endtabs %}

See [Devices on TR-069 and TR-369](scripts.md#devices-on-tr-069-and-tr-369) for the meaning of the identifier and protocol fields.

`data_model` reflects the CWMP root data model reported by the CPE, either `"TR-098"` (`InternetGatewayDevice.`) or `"TR-181"` (`Device.`); it is empty for USP-only devices.

Example:

```lua
SERIAL_NUMBER = "HUAWNFYC-35454645"
local deviceAttributes = get_device(SERIAL_NUMBER)
if type(deviceAttributes) == "boolean" then
  print("device " .. SERIAL_NUMBER .. " not found")
else
  for key, value in pairs(deviceAttributes) do
    print(key .. ": " .. tostring(value))
  end
end
```

### listen\_to\_new\_device()

Receive all new device attributes that connect to Oktopus, independent of the protocol.

#### Params:

1.  Callback function with new device data (required)

    ```json
    {
        "sn": "HUAWNFYC-35454645",
        "sn_v2": "HUAWNFYC-35454645",
        "usp_endpoint_id": "",
        "model": "WS7001-40",
        "vendor": "Huawei Technologies Co., Ltd.",
        "version": "",
        "product_class": "Huawei",
        "alias": "",
        "status": 2,
        "protocol": "tr069",
        "cwmp": true,
        "usp": false,
        "cwmp_online": true,
        "usp_online": false,
        "preferred_protocol": "cwmp"
    }
    ```

    A CPE already known on one protocol that connects over the other one is the same device, not a new one.
2.  Parallelism \[integer] (optional)

    Number of isolated Lua VMs the listener runs to process events concurrently, as for [listen\_to\_cwmp\_event()](scripts.md#listen_to_cwmp_event). Defaults to `1`. See [Event listener concurrency](scripts.md#event-listener-concurrency).

Example:

```lua
function listen_to_new_device_callback(new_device)
  for key, value in pairs(new_device) do
    print(key .. ": " .. tostring(value))
  end
end
listen_to_new_device(listen_to_new_device_callback)
```

### sleep()

Blocks the code execution for certain time.

#### Params:

1. Time duration \[integer]\
   Seconds of blocking the code execution.

Example:

```lua
while true do
  print("I'm going to appear again after 20 seconds")
  sleep(20)
end
```

### cron()

Run a callback on a schedule, e.g. every day at 03:00 or every Monday at 08:30. Unlike a `while true` loop with [sleep()](scripts.md#sleep), runs happen at fixed times of the day and don't drift.

`cron()` never returns while the script is running, the same way the listeners don't. It must be the last statement of the script, a script can have only one `cron()` call, and it can't be combined with [listen\_to\_cwmp\_event()](scripts.md#listen_to_cwmp_event), [listen\_to\_usp\_event()](scripts.md#listen_to_usp_event) or [listen\_to\_new\_device()](scripts.md#listen_to_new_device): whichever comes first blocks the other.

#### Params:

1.  Expression \[string]

    Standard 5-field cron expression: `minute hour day-of-month month day-of-week`. The shortcuts `@hourly`, `@daily`, `@weekly`, `@monthly` and `@every <duration>` (e.g. `@every 30m`) are also accepted.

    ```
    "0 3 * * *"     every day at 03:00
    "30 8 * * 1"    every Monday at 08:30
    "*/15 * * * *"  every 15 minutes
    "0 0 1 * *"     on the first day of each month at 00:00
    ```
2.  Callback function (required)

    Receives a table describing the current run (see Return).
3.  Options \[table] (optional)

    * `timezone` \[string]: IANA time zone the expression is evaluated in, e.g. `"America/Sao_Paulo"`. Defaults to `"UTC"`. Don't use a `CRON_TZ=` prefix inside the expression, use this option instead.
    * `duration` \[integer or string]: length of the run window, in seconds like [sleep()](scripts.md#sleep) (`7200`) or as a duration string (`"2h"`, `"90m"`). See [Run window](scripts.md#run-window).
    * `run_on_start` \[boolean]: also run once as soon as the script starts, instead of waiting for the first scheduled time. Defaults to `false`.

Return:

The callback receives a table:

```json
{
    "unix": 1791439200,
    "iso": "2026-10-08T03:00:00-03:00",
    "ends_at": 1791446400
}
```

* `unix` and `iso` are the time the run was scheduled to start, `iso` in the configured `timezone`.
* `ends_at` is the end of the run window as a unix timestamp. It's only present when `duration` is set.
* `window_open()` is a function that returns `false` once `ends_at` has passed. Without `duration` it always returns `true`.

#### Run window

A cron expression only sets when a run starts; the callback then runs until it returns. To limit work to a time window, e.g. from 03:00 to 05:00, set `duration` and call `window_open()` between units of work. The callback is never interrupted, so a device is never left half-processed, but a run can end a little after `ends_at`.

If the script starts inside a window — it was edited, reactivated or the service restarted at 04:00 for a 03:00–05:00 window — the run resumes right away and still ends at 05:00. `@every` schedules have no fixed start time, so they don't resume.

{% hint style="info" %}
The Lua `os` library isn't available to scripts, so use `window_open()` rather than `os.time()` to check the window.
{% endhint %}

#### Behaviour

* Runs never overlap: if a run is still going when the next one is due, that run is skipped, not delayed.
* An error inside the callback is written to the script log and the schedule continues.
* An invalid expression, timezone or duration makes the script fail at startup, with the error in the script log.
* Every instance of the scripts service runs every active script, so with more than one instance the job runs once per instance.

Example:

{% tabs %}
{% tab title="Daily" %}
```lua
cron("0 3 * * *", function(run)
    print("Daily job started at " .. run.iso)

    local devices = get_all_devices()
    for i = 1, #devices do
        refresh_device_parameters(devices[i].sn)
    end
end, { timezone = "America/Sao_Paulo" })
```
{% endtab %}

{% tab title="Time window" %}
```lua
-- every day from 03:00 to (at most) 05:00, São Paulo time
cron("0 3 * * *", function(run)
    local devices = get_all_devices()
    for i = 1, #devices do
        if not run.window_open() then
            print("Window closed, stopping until tomorrow")
            break
        end
        refresh_device_parameters(devices[i].sn)
    end
end, { timezone = "America/Sao_Paulo", duration = "2h" })
```
{% endtab %}

{% tab title="Run on start" %}
```lua
-- run once when the script starts, then every 6 hours
cron("0 */6 * * *", function(run)
    print("Running at " .. run.iso)
end, { run_on_start = true })
```
{% endtab %}
{% endtabs %}

### create\_or\_update\_device\_credential()

#### Params:

1. Username \[string]
2. Password \[string]

Return:

_Bool_ value indicating _true_ if the operation was successfull or _false_ if there was an error.

Example:

```lua
local username = "test"
local password = "test"

if create_or_update_device_credential(username, password) then
  print("success")
else
  print("error")
end
```

### generate\_random\_string()

#### Params:

1. Length \[int]\
   Size of the string to be generated

Example:

```lua
local username = "deviceX"
local password = generate_random_string(10)

if create_or_update_device_credential(username, password) then
  print("success")
else
  print("error")
end
```

### delete\_device()

Remove the device from the database, **with all its connections**: a dual-stack CPE loses both its TR-069 and its TR-369 side, and the ACS forgets it. The device shows up again only when it reconnects, without its alias, labels or map location.

To drop only one protocol of a CPE — e.g. its TR-069 side after migrating it to TR-369 — use [remove\_device\_protocol()](scripts.md#remove_device_protocol) instead.

#### Params:

1.  Device identifier \[string]

    Serial number, `sn_v2` or USP Agent Endpoint ID of the CPE to be removed.

Return:

&#x20;_Bool_ value indicating _true_ if the operation was successfull and the device was removed from database or _false_ if there was an error.

Example:

```lua
local sn = "mqtt_client_92"
if delete_device(sn) then
  print("device " .. sn .. " successfully deleted")
else
  print("error to delete device ".. sn)
end
```

### remove\_device\_protocol()

Remove one protocol from a device and keep the other one. Use it after migrating a CPE from TR-069 to TR-369 (or the other way round), so the device keeps its TR-369 side, alias, labels and map location while its old connection is dropped.

* `"cwmp"` removes the TR-069 side: the ACS forgets the CPE and the device is no longer `cwmp`. If the CPE calls the ACS again, it is registered back on the same device.
* `"usp"` removes the TR-369 side: its connections and its Endpoint ID.

The device status is recalculated from the connection left. If the CPE had no other protocol, the device is removed, as with [delete\_device()](scripts.md#delete_device).

#### Params:

1.  Device identifier \[string]

    Serial number, `sn_v2` or USP Agent Endpoint ID of the CPE.
2.  Protocol \[string]

    `"cwmp"` or `"usp"`.

Return:

* `true` when the protocol was removed.
* `false` and an error message otherwise, e.g. `"Device not found (code 404)"`, `"device is not linked on that protocol (code 400)"` or a usage error for an invalid protocol.

Example:

```lua
-- after the CPE is connected over TR-369 and CWMP was disabled on it
local serial_number = "S240Y00000001"
local ok, err = remove_device_protocol(serial_number, "cwmp")
if ok then
  print(serial_number .. " | TR-069 side removed, device kept on TR-369")
else
  print(serial_number .. " | failed to remove the TR-069 side: " .. err)
end
```

### set\_device\_model()

Update the model attribute of a device in the database.

#### Params:

1.  Serial Number \[string]

    The CPE unique identifier.
2.  Model \[string]

    The new model value to set.

Return:

_Bool_ value indicating _true_ if the operation was successfull or _false_ if there was an error.

Example:

```lua
local sn = "HUAWNFYC-35454645"
local model = "WS7001-40"

if set_device_model(sn, model) then
  print("device " .. sn .. " model updated to " .. model)
else
  print("error to update device " .. sn .. " model")
end
```

### get\_device\_labels()

Get the labels of a device.

Labels are `name`:`value` pairs, and a label can have labels of its own in `children`, forming a tree (e.g. `condominium:residencial > block:A > floor:331`). Labels named `connection` are added and removed by Oktopus from the results of the Connection Requests sent to the device (`connection:timeout`, `connection:cpe busy`, ...).

#### Params:

1.  Serial Number \[string]

    The CPE unique identifier.

Return:

A table with `ok` \[boolean], `error_message` \[string], `error_code` \[number] and, when `ok` is true, `labels` \[table]: a list of labels, each one with `name` \[string], `value` \[string] and, when it has labels of its own, `children` \[table] in the same format. A device without labels returns an empty list. An unknown device returns `error_code` 404.

[get\_device()](scripts.md#get_device) also returns the labels, in its `label` field, as JSON text.

Example:

```lua
local function print_labels(labels, indent)
    indent = indent or ""
    for _, label in ipairs(labels) do
        print(indent .. label.name .. ":" .. label.value)
        if label.children then
            print_labels(label.children, indent .. "  ")
        end
    end
end

local result = get_device_labels("HUAWNFYC-35454645")
if result.ok then
    print_labels(result.labels)
else
    print("Failed to get labels: " .. result.error_message)
end
```

### change\_device\_labels()

Add, remove and move labels of a device, leaving its other labels as they are.

The changes are applied to the labels stored when the call is handled, so a `connection` label Oktopus adds or removes at the same time is kept. Prefer it to [set\_device\_labels()](scripts.md#set_device_labels) when the script only cares about some labels.

#### Params:

1.  Serial Number \[string]

    The CPE unique identifier.
2.  Changes \[table]

    *   `add` \[table, optional]: labels to add, each one a table with `name` and `value` and, to nest it, `parent`: a table with the `name` and `value` of a label the device has or that is added in the same call. Adding a label the device already has moves it, with its children, under `parent`, or to the top level without `parent`.
    *   `remove` \[table, optional]: labels to remove, each one a table with `name` and `value`. Their children move to the removed label's parent. Removing a label the device doesn't have changes nothing.

Names and values are strings of up to 100 characters; numbers are taken as text (`value = 331` is `"331"`). A `name`:`value` pair appears once per device, a label can't be nested under itself or one of its children, `connection` labels stay at the top level, and a device has at most 50 labels.

Return:

A table with `ok` \[boolean], `error_message` \[string] and `error_code` \[number]. When a change breaks a rule, `error_code` is 400, `error_message` says why and no label is changed.

Example:

```lua
local result = change_device_labels("HUAWNFYC-35454645", {
    add = {
        { name = "condominium", value = "residencial" },
        { name = "block", value = "A", parent = { name = "condominium", value = "residencial" } },
        { name = "floor", value = "331", parent = { name = "block", value = "A" } },
    },
    remove = {
        { name = "plan", value = "300 mega" },
    },
})
if not result.ok then
    print("Failed to change labels: " .. result.error_message)
end
```

### set\_device\_labels()

Replace all the labels of a device, the `connection` ones included, with a list of labels.

#### Params:

1.  Serial Number \[string]

    The CPE unique identifier.
2.  Labels \[table]

    A list of labels in the format [get\_device\_labels()](scripts.md#get_device_labels) returns: each one a table with `name`, `value` and, optionally, `children`. An empty list removes all the labels.

The same rules as [change\_device\_labels()](scripts.md#change_device_labels) apply.

Return:

A table with `ok` \[boolean], `error_message` \[string] and `error_code` \[number].

Example:

```lua
local result = set_device_labels("HUAWNFYC-35454645", {
    { name = "condominium", value = "residencial", children = {
        { name = "block", value = "A" },
    } },
    { name = "plan", value = "500 mega" },
})
if not result.ok then
    print("Failed to set labels: " .. result.error_message)
end
```

### get\_all\_devices()

Retrieve all devices saved on the database.

Return:

List of device objects.

```json
[
    {
        "sn": "HUAWNFYC-35454645",
        "sn_v2": "HUAWNFYC-35454645",
        "usp_endpoint_id": "",
        "model": "WS7001-40",
        "vendor": "Huawei Technologies Co., Ltd.",
        "version": "",
        "product_class": "Huawei",
        "alias": "",
        "status": 2,
        "protocol": "tr069",
        "cwmp": true,
        "usp": false,
        "cwmp_online": true,
        "usp_online": false,
        "preferred_protocol": "cwmp"
    },
    {
        "sn": "S240Y00000002",
        "sn_v2": "S240Y00000002",
        "usp_endpoint_id": "os::AABBCC-S240Y00000002",
        "model": "EX5601-T0",
        "vendor": "Zyxel",
        "version": "V5.70(ACDZ.6.2)C0",
        "product_class": "EX5601-T0",
        "alias": "",
        "status": 2,
        "protocol": "tr369",
        "cwmp": false,
        "usp": true,
        "cwmp_online": false,
        "usp_online": true,
        "preferred_protocol": "usp"
    },
    ...
]
```

A dual-stack CPE is listed once.

Example:

```lua
local devices = get_all_devices()

for i = 1, #devices do
    local device = devices[i]
    print("  SN: " .. device.sn)
end
```

### list\_devices()

List the devices that match a set of filters, one page at a time. It accepts the same filters as the device list in the Oktopus API and UI. Only devices of the script's own organization are returned.

#### Params:

1.  Filters \[table] (optional)

    All filters are optional and combined with AND. Empty strings are ignored.

    | Filter          | Type    | Matches                                                                    |
    | --------------- | ------- | -------------------------------------------------------------------------- |
    | `sn`            | string  | Exact serial number or USP Agent Endpoint ID                               |
    | `sn_v2`         | string  | Exact device serial number                                                 |
    | `vendor`        | string  | Exact vendor                                                               |
    | `model`         | string  | Exact model                                                                |
    | `version`       | string  | Exact software version                                                     |
    | `type`          | string  | Exact product class                                                        |
    | `alias`         | string  | Alias containing the text, case insensitive                                |
    | `status`        | integer | `0` offline, `1` associating, `2` online, `3` unknown                      |
    | `protocol`      | string  | `"tr069"` (known to the ACS), `"tr369"` (known over USP) or `"dual-stack"` (both) |
    | `datamodel`     | string  | `"TR-181"` or `"TR-098"`                                                   |
    | `ip`            | string  | Exact public IP                                                            |
    | `connection_ip` | string  | Connection IP starting with the text                                       |
    | `pppoe_user`    | string  | Exact PPPoE username                                                       |
    | `wan_mac`       | string  | Exact WAN MAC address                                                      |
    | `label`         | table   | Devices with all the labels listed, e.g. `{ { name = "City", value = "SP" } }` |

    `sn` and `sn_v2` look up a single device, so they can't be combined with other filters.

    With `protocol`, `status` is the status of that protocol's connection: `{ protocol = "tr369", status = 2 }` lists the CPEs whose TR-369 connection is online, including dual-stack CPEs whose TR-069 side is offline. Without `protocol`, `status` is the status of the device as a whole.

    Sorting and pagination options:

    * `status_order`, `last_seen_order` or `uptime_order` \[string]: `"asc"` or `"desc"`. Only one sort can be used at a time. Defaults to `status_order = "asc"`.
    * `page_number` \[integer]: page to return, starting at `0`. Defaults to `0`.
    * `page_size` \[integer]: devices per page, from `1` to `100`. Defaults to `20`.

    An unknown filter name or a value of the wrong type returns an error instead of listing devices.

Return:

A _table_ is always returned:

```json
{
    "ok": true,
    "error_message": "",
    "error_code": 200,
    "total": 45,
    "page": 0,
    "size": 20,
    "pages": 3,
    "devices": [
        {
            "sn": "HUAWNFYC-35454645",
            "sn_v2": "35454645",
            "usp_endpoint_id": "",
            "model": "WS7001-40",
            "vendor": "Huawei Technologies Co., Ltd.",
            "version": "",
            "product_class": "Huawei",
            "alias": "",
            "status": 2,
            "protocol": "tr069",
            "cwmp": true,
            "usp": false,
            "cwmp_online": true,
            "usp_online": false,
            "preferred_protocol": "cwmp",
            "data_model": "TR-181",
            "pppoe_user": "customer123",
            "public_ip": "200.10.20.30",
            "ipv6": "",
            "connection_ip": "200.10.20.30",
            "wan_mac": "AA:BB:CC:DD:EE:FF",
            "label": "[{\"name\":\"City\",\"value\":\"SP\"}]",
            "uptime": 3600,
            "last_seen": "2026-10-08T12:00:00Z",
            "created_at": "2025-03-14T09:30:00Z"
        }
    ]
}
```

* `total` is the number of devices matching the filters, across all pages; `pages` is the number of pages for the chosen `page_size`.
* When no device matches, or `page_number` is past the last page, `ok` is `true` and `devices` is empty.
* When `ok` is `false`, `error_message` and `error_code` explain why: `400` for invalid filters, `503` when the device service isn't available.
* `last_seen` and `created_at` are RFC 3339 dates in UTC, and are absent when unknown.

Example:

{% tabs %}
{% tab title="Single page" %}
```lua
local result = list_devices({ vendor = "Zyxel", status = 2, protocol = "tr069" })
if not result.ok then
    print("Failed to list devices: " .. result.error_message)
    return
end

print(result.total .. " devices found")
for _, device in ipairs(result.devices) do
    print(device.sn .. " | " .. device.model .. " | " .. device.version)
end
```
{% endtab %}

{% tab title="All pages" %}
```lua
local page = 0
while true do
    local result = list_devices({
        model = "EX5601-T0",
        label = { { name = "City", value = "SP" } },
        page_number = page,
        page_size = 100,
    })
    if not result.ok then
        print("Failed to list devices: " .. result.error_message)
        break
    end
    if #result.devices == 0 then
        break
    end

    for _, device in ipairs(result.devices) do
        refresh_device_parameters(device.sn)
    end
    page = page + 1
end
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Pages are read one at a time, so devices that change while the script runs can move between pages. If the changes your script makes remove devices from the filter (e.g. filtering by `version` and upgrading the firmware), always request `page_number = 0` until no devices are left, otherwise part of the devices are skipped. In that case, stop once a page only returns devices the script already tried, so devices that fail don't keep the loop running forever.
{% endhint %}

### refresh\_device\_parameters()

Sync device saved parameters, as PPPoE user, IP address and WAN MAC.

Params:

1. Serial number / USP agent endpoint id \[string]\
   The unique identifier of the CPE to be removed.

Return: _Bool_ value indicating f the operation was successfully executed ot not.

Example:

```lua
if refresh_device_parameters("sn-test-1") == false then
    print("Failed to refresh device parameters")
else
    print("Device parameters refreshed successfully")
end
```

### http\_request()

Make an HTTP call to a third-party REST API to gather or send data. Useful for integrating scripts with external systems (billing, ticketing, monitoring, etc).

Only `http`/`https` URLs are accepted; URLs with embedded credentials (e.g. `http://user:pass@host/`) are rejected; this function can only reach external/public hosts.

#### Params:

1.  Method \[string]

    HTTP method, e.g. `"GET"`, `"POST"`, `"PUT"`, `"PATCH"`, `"DELETE"`. Defaults to `"GET"` if empty.
2.  URL \[string]

    Full request URL. Must start with `http://` or `https://`.
3.  Headers \[table] (optional)

    Table of header name/value pairs to send with the request.
4.  Body \[string] (optional)

    Request body. Commonly used with `POST`/`PUT`/`PATCH`. Use [json\_encode()](scripts.md#json_encode) to build a JSON body.

Return:

A _table_ is always returned:

```json
{
    "ok": true,
    "status_code": 200,
    "body": "{\"plan\": \"gold\"}",
    "headers": {
        "Content-Type": "application/json"
    },
    "error_message": ""
}
```

* `ok` is `true` when the request completed with a `2xx` status code.
* `error_message` is populated when the request could not be completed at all (invalid URL, blocked target, timeout, connection error) — it does not mean the remote API returned an HTTP error.
* Use `body` together with [json\_decode()](scripts.md#json_decode) to parse JSON responses.

Example:

{% tabs %}
{% tab title="GET" %}
```lua
local response = http_request("GET", "https://api.example.com/customers/12345", {
    ["Authorization"] = "Bearer some-api-token",
    ["Accept"] = "application/json",
}, "")

if response.ok == false then
    print("HTTP request failed | status: " .. tostring(response.status_code) .. " | error: " .. tostring(response.error_message))
    return
end

local data, err = json_decode(response.body)
if err ~= nil then
    print("Failed to decode JSON response: " .. err)
    return
end

print("Customer plan: " .. tostring(data["plan"]))
```
{% endtab %}

{% tab title="POST" %}
```lua
local payload, encErr = json_encode({ status = "active", updated_by = "lua-script" })
if encErr ~= nil then
    print("Failed to encode JSON payload: " .. encErr)
    return
end

local response = http_request("POST", "https://api.example.com/customers/12345", {
    ["Authorization"] = "Bearer some-api-token",
    ["Content-Type"] = "application/json",
}, payload)

if response.ok then
    print("Customer updated successfully")
else
    print("Failed to update customer | status: " .. tostring(response.status_code))
end
```
{% endtab %}
{% endtabs %}

### json\_decode()

Parse a JSON string into a Lua table (or scalar value). Commonly used to read the `body` returned by [http\_request()](scripts.md#http_request).

#### Params:

1. JSON string \[string]

Return:

Two values are returned: the decoded value (table, string, number, boolean or `nil`), and an error message \[string] that is `nil` when decoding succeeds.

Example:

```lua
local data, err = json_decode('{"sn": "HUAWNFYC-35454645", "online": true}')
if err ~= nil then
    print("Failed to decode JSON: " .. err)
else
    print("sn: " .. data.sn)
end
```

### json\_encode()

Convert a Lua table (or scalar value) into a JSON string. Commonly used to build the `body` sent through [http\_request()](scripts.md#http_request).

#### Params:

1. Value \[table, string, number or boolean]

Return:

Two values are returned: the encoded JSON \[string], and an error message \[string] that is `nil` when encoding succeeds.

Example:

```lua
local json, err = json_encode({ sn = "HUAWNFYC-35454645", online = true })
if err ~= nil then
    print("Failed to encode JSON: " .. err)
else
    print(json)
end
```

### get\_service\_instances()

List the [service instances](services.md#service-instances) attached to a device.

#### Params:

1.  Serial Number \[string]

    The CPE unique identifier.

Return:

A table with `ok` \[boolean], `error_message` \[string], `error_code` \[number] and, on success, `instances` \[table] — an array of tables, each with `id`, `device_id`, `service_id`, `status` and `variables`:

```json
{
    "ok": true,
    "error_message": "",
    "error_code": 200,
    "instances": [
        {
            "id": "665f1b2e8c2a4a1b2c3d4e5f",
            "device_id": "HUAWNFYC-35454645",
            "service_id": "665f1a1e8c2a4a1b2c3d4e5e",
            "status": "provisioned",
            "variables": { "pppoe_username": "customer123" }
        }
    ]
}
```

Example:

```lua
local result = get_service_instances("HUAWNFYC-35454645")
if not result.ok then
    print("Failed to list service instances: " .. result.error_message)
else
    for _, instance in ipairs(result.instances) do
        print(instance.id .. " -> " .. instance.status)
    end
end
```

### create\_service\_instance()

Attach a service definition to a device, creating a new service instance.

#### Params:

1. Serial Number \[string] — the CPE unique identifier.
2. Service Definition ID \[string].
3. Variables \[table, optional] — the service-specific variable values for this device.

Return:

A table with `ok` \[boolean], `error_message` \[string] and `error_code` \[number]. The created instance's id is not returned — call [get\_service\_instances()](scripts.md#get_service_instances) to look it up.

Example:

```lua
local result = create_service_instance("HUAWNFYC-35454645", "665f1a1e8c2a4a1b2c3d4e5e", {
    pppoe_username = "customer123",
    pppoe_password = "s3cr3t",
})
if not result.ok then
    print("Failed to create service instance: " .. result.error_message)
end
```

### edit\_service\_instance()

Replace an existing service instance's device and variables. The service definition id cannot be changed.

#### Params:

1. Service Instance ID \[string].
2. Serial Number \[string] — the CPE unique identifier.
3. Service Definition ID \[string] — must match the instance's current service definition.
4. Variables \[table, optional] — the new service-specific variable values.

Return:

A table with `ok` \[boolean], `error_message` \[string] and `error_code` \[number].

Example:

```lua
local result = edit_service_instance(
    "665f1b2e8c2a4a1b2c3d4e5f",
    "HUAWNFYC-35454645",
    "665f1a1e8c2a4a1b2c3d4e5e",
    { pppoe_username = "customer123", pppoe_password = "new-password" }
)
if not result.ok then
    print("Failed to edit service instance: " .. result.error_message)
end
```

### delete\_service\_instance()

Delete a service instance.

#### Params:

1. Service Instance ID \[string].

Return:

A table with `ok` \[boolean], `error_message` \[string] and `error_code` \[number].

Example:

```lua
local result = delete_service_instance("665f1b2e8c2a4a1b2c3d4e5f")
if not result.ok then
    print("Failed to delete service instance: " .. result.error_message)
end
```

### apply\_service\_instance()

Run a service instance's provisioning script against its device right away, instead of waiting for its trigger event (see [Manual Execution](services.md#manual-execution)).

#### Params:

1. Service Instance ID \[string].

Return:

A table with `ok` \[boolean], `error_message` \[string], `error_code` \[number] and, on success, `status` \[string] (`"provisioned"` or `"failed"`). `ok` reflects whether the request itself succeeded; `status` is the actual provisioning outcome — a script can legitimately fail provisioning even though the request succeeded (`ok = true`, `status = "failed"`).

Example:

```lua
local result = apply_service_instance("665f1b2e8c2a4a1b2c3d4e5f")
if not result.ok then
    print("Failed to apply service instance: " .. result.error_message)
elseif result.status ~= "provisioned" then
    print("Service instance provisioning failed")
else
    print("Service instance provisioned")
end
```

### apply\_service\_instance\_and\_forget()

Trigger a service instance's provisioning script the same way [apply\_service\_instance()](scripts.md#apply_service_instance) does, but don't wait for it to run to completion — the request is enqueued and the function returns immediately. Because it doesn't wait for a response, it can't report the final `status`, and `ok` only reflects whether the message was enqueued locally, not whether the zero-touch-provisioning service actually received or ran it.

Use this when applying a service instance whose script may run long (e.g. it calls [sleep()](scripts.md#sleep) or does several sequential CPE round trips) and the caller doesn't need to wait for the outcome.

#### Params:

1. Service Instance ID \[string].

Return:

A table with `ok` \[boolean], `error_message` \[string] and `error_code` \[number]. There is no `status` field.

Example:

```lua
local result = apply_service_instance_and_forget("665f1b2e8c2a4a1b2c3d4e5f")
if not result.ok then
    print("Failed to enqueue service instance apply: " .. result.error_message)
end
```

### notify()

Send a message through connectors of the organization (Slack, webhook, e-mail), configured in **Settings › Connectors**. The call waits while the connectors are delivered, retries included, so it can take a few seconds when a connector is failing.

#### Params:

1. Connector IDs \[string or table] (required)\
   A connector ID, or a list of connector IDs. In the Flow view, the **Notify** step lists the connectors by name and writes their IDs in the code; through the API they are the `id` of each connector returned by `GET /api/notifications/channels`. The ID does not change when a connector is renamed.
2. Message \[table] (required)
   * `title` \[string] and `text` \[string]: at least one of them is required
   * `severity` \[string] (optional): `info` (default), `warning` or `error`
   * `fields` \[table] (optional): `name = value` pairs shown with the message; numbers and booleans are written as text
   * `topic` \[string] (optional): groups the message in the deliveries list. Defaults to `script`

Return:

A table with `ok` \[boolean], `error_message` \[string], `error_code` \[number] and, when the notifier answered, `deliveries`: one entry per connector with `channel_id`, `type`, `status` (`sent` or `failed`), `error` and `at`.

```json
{
    "ok": true,
    "error_message": "",
    "error_code": 200,
    "deliveries": [
        {
            "channel_id": "66f1c2e4b0a1b2c3d4e5f601",
            "type": "slack",
            "status": "sent",
            "error": "",
            "at": "2026-11-07T18:00:02Z"
        }
    ]
}
```

`error_code` is `400` for an invalid argument, an unknown connector or a message with neither `title` nor `text`, `503` when the notifier is not running and `504` when it does not answer in time.

Example:

```lua
local result = notify({ "66f1c2e4b0a1b2c3d4e5f601", "66f1c2e4b0a1b2c3d4e5f602" }, {
    title = "CPE EX220-22F1A9: hardware degraded",
    text = "CPU at 94% for 3 evaluations",
    severity = "warning",
    fields = { CPE = "EX220-22F1A9", Score = 19 },
})
if not result.ok then
    print("notify failed: " .. result.error_message)
end
```

Notify on every degraded CPE metric:

```lua
listen_to_qoe_event("*", "degraded", function(event)
    notify("66f1c2e4b0a1b2c3d4e5f601", {
        title = event.sn .. ": " .. event.metric .. " " .. event.category,
        text = "Health score " .. tostring(event.score),
        severity = "warning",
    })
end)
```

### device\_qoe()

Get the last QoE (network quality) evaluation of a CPE.

#### Params:

1. Serial number \[string] (required)

Return:

The evaluation as a table, with the health score of each metric (`overallHealthScore`, `pingHealthScore`, `throughputHealthScore`, `badSignalHealthScore`, `hardwareHealthScore`, `channelNoiseHealthScore`, `ponHealthScore`, `cellularHealthScore`, `stabilityHealthScore`, `interfaceErrorsHealthScore`) and the inputs synapse used. On failure it returns a table with `error_message` \[string] and `error_code` \[number]: `400` empty serial number, `404` CPE never evaluated, `503` service not running, `504` timeout. Check `error_message` before reading the scores.

Example:

```lua
local qoe = device_qoe("EX220-22F1A9")
if qoe.error_message then
    print("No QoE: " .. qoe.error_message)
else
    print("Overall health: " .. tostring(qoe.overallHealthScore))
end
```

## Examples

The scripts below are adapted from real-world scenario automations built by Oktopus.

### Migrate CWMP (TR-069) CPE to USP (TR-369)

Some CPE vendors ship devices with a proprietary, disabled-by-default USP agent running alongside the TR-069 agent (e.g. Zyxel's `X_ZYXEL_Enable` parameter). This is a common pattern to migrate such a fleet from CWMP to USP without a firmware upgrade: listen for CWMP events, bootstrap the on-board USP agent entirely through CWMP `SetParameterValues`/`AddObject` calls, confirm the device shows up connected over USP, then disable CWMP so the device is fully USP-managed going forward.

While the migration runs the CPE is one dual-stack device: when the USP agent connects, its TR-369 side joins the device the ACS already knows. The script therefore checks `usp_online` (not `usp`, which is already `true` for a CPE known over TR-369 whose agent is down) and ends with [remove\_device\_protocol()](scripts.md#remove_device_protocol), which drops only the TR-069 side — [delete\_device()](scripts.md#delete_device) would remove the whole CPE, TR-369 side included.

```lua
-- ---- Fill in with your own environment settings ----
local PASSWORD_LENGTH = 30
local MAX_ATTEMPTS_TO_GET_DEVICE = 3
local TIME_TO_WAIT_FOR_USP_DEVICE_CONNECTION = 10
local CONTROLLER_ENDPOINT_ID = ""     -- e.g. "proto::oktopus"
local CONTROLLER_ALIAS = "oktopus"
local MQTT_BROKER_ADDRESS = ""        -- your MQTT broker hostname
local MQTT_BROKER_PORT = 1883
local MQTT_BROKER_TLS_PORT = 8883
local TRANSPORT_PROTOCOL = "TCP/IP"
local TRANSPORT_PROTOCOL_ENCRYPTED = "TLS"
local CA_CERTIFICATE_URL = ""         -- CA cert the CPE should trust to reach your broker over TLS
-- ------------------------------------------------------

local function build_get_usp_endpoint_id_xml()
    return [[<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:dslforum-org:cwmp-1-0" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <soap:Header><cwmp:ID soap:mustUnderstand="1">]] .. generate_random_string(8) .. [[</cwmp:ID></soap:Header>
  <soap:Body>
    <cwmp:GetParameterValues>
      <ParameterNames soapenc:arrayType="xsd:string[1]">
        <string>Device.LocalAgent.EndpointID</string>
      </ParameterNames>
    </cwmp:GetParameterValues>
  </soap:Body>
</soap:Envelope>]]
end

local function build_add_object_xml(object_name)
    return [[<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:dslforum-org:cwmp-1-0" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <soap:Header><cwmp:ID soap:mustUnderstand="1">]] .. generate_random_string(8) .. [[</cwmp:ID></soap:Header>
  <soap:Body>
    <cwmp:AddObject>
      <ObjectName>]] .. object_name .. [[</ObjectName>
      <ParameterKey></ParameterKey>
    </cwmp:AddObject>
  </soap:Body>
</soap:Envelope>]]
end

local function build_set_zyxel_usp_enable_xml(enabled)
    return [[<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:dslforum-org:cwmp-1-0" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <soap:Header><cwmp:ID soap:mustUnderstand="1">]] .. generate_random_string(8) .. [[</cwmp:ID></soap:Header>
  <soap:Body>
    <cwmp:SetParameterValues>
      <ParameterList soapenc:arrayType="cwmp:ParameterValueStruct[1]">
        <ParameterValueStruct>
          <Name>Device.LocalAgent.X_ZYXEL_Enable</Name>
          <Value xsi:type="xsd:boolean">]] .. (enabled and "1" or "0") .. [[</Value>
        </ParameterValueStruct>
      </ParameterList>
      <ParameterKey></ParameterKey>
    </cwmp:SetParameterValues>
  </soap:Body>
</soap:Envelope>]]
end

-- Builds a SetParameterValues envelope from a list of { name, value, type } entries
local function build_set_parameter_values_xml(params)
    local structs = {}
    for _, p in ipairs(params) do
        table.insert(structs, [[
        <ParameterValueStruct>
          <Name>]] .. p.name .. [[</Name>
          <Value xsi:type="]] .. p.type .. [[">]] .. p.value .. [[</Value>
        </ParameterValueStruct>]])
    end
    return [[<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soapenc="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:cwmp="urn:dslforum-org:cwmp-1-0" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <soap:Header><cwmp:ID soap:mustUnderstand="1">]] .. generate_random_string(8) .. [[</cwmp:ID></soap:Header>
  <soap:Body>
    <cwmp:SetParameterValues>
      <ParameterList soapenc:arrayType="cwmp:ParameterValueStruct[]] .. #params .. [[]">]] .. table.concat(structs) .. [[
      </ParameterList>
      <ParameterKey></ParameterKey>
    </cwmp:SetParameterValues>
  </soap:Body>
</soap:Envelope>]]
end

-- Polls get_device() until the CPE's TR-369 connection is online, or gives up
local function is_device_connected_to_usp(usp_agent_endpoint_id)
    for attempt = 1, MAX_ATTEMPTS_TO_GET_DEVICE do
        sleep(TIME_TO_WAIT_FOR_USP_DEVICE_CONNECTION * attempt)
        local device = get_device(usp_agent_endpoint_id)
        if type(device) == "table" and device.usp_online then
            return true
        end
    end
    return false
end

-- Drops the TR-069 side of the CPE and keeps its TR-369 side
local function remove_cwmp_side(serial_number)
    local ok, err = remove_device_protocol(serial_number, "cwmp")
    if not ok then
        print("SN: " .. serial_number .. " | failed to remove the TR-069 side | " .. tostring(err))
    end
    return ok
end

local function migrate_cpe_to_usp(serial_number)
    local get_id_result = send_cwmp_message(serial_number, build_get_usp_endpoint_id_xml(), 0, true)
    if get_id_result["error_message"] ~= nil then
        print("SN: " .. serial_number .. " | failed to read USP endpoint id | " .. get_id_result["error_message"])
        return
    end

    local usp_agent_endpoint_id = get_id_result["Device.LocalAgent.EndpointID"]
    if usp_agent_endpoint_id == nil or usp_agent_endpoint_id == "" then
        print("SN: " .. serial_number .. " | USP endpoint id is empty, device may not support USP")
        return
    end

    local existing_device = get_device(usp_agent_endpoint_id)
    if type(existing_device) == "table" and existing_device.usp_online then
        print("SN: " .. serial_number .. " | already connected over USP, removing the TR-069 side")
        remove_cwmp_side(serial_number)
        return
    end

    local password = generate_random_string(PASSWORD_LENGTH)
    local credential_result = create_or_update_device_credential(usp_agent_endpoint_id, password)
    if credential_result["ok"] == false then
        print("SN: " .. serial_number .. " | failed to create device credential | " .. credential_result["error_msg"])
        return
    end

    -- 1. Add Local Agent MTP
    local mtp_result = send_cwmp_message(serial_number, build_add_object_xml("Device.LocalAgent.MTP."), 2, true)
    if mtp_result["error_message"] ~= nil then
        print("SN: " .. serial_number .. " | failed to add MTP | " .. mtp_result["error_message"])
        return
    end
    local mtp_instance = mtp_result.instance_number

    -- 2. Add MQTT Client (plain MQTT for now, upgraded to TLS once USP is confirmed)
    local mqtt_result = send_cwmp_message(serial_number, build_add_object_xml("Device.MQTT.Client."), 2, true)
    if mqtt_result["error_message"] ~= nil or mqtt_result.instance_number == 0 then
        print("SN: " .. serial_number .. " | failed to add MQTT client | " .. mqtt_result["error_message"])
        return
    end
    local mqtt_instance = mqtt_result.instance_number

    -- 3. Add Local Agent Controller
    local controller_result = send_cwmp_message(serial_number, build_add_object_xml("Device.LocalAgent.Controller."), 2, true)
    if controller_result["error_message"] ~= nil then
        print("SN: " .. serial_number .. " | failed to add controller | " .. controller_result["error_message"])
        return
    end
    local controller_instance = controller_result.instance_number

    -- 4. Add Local Agent Controller MTP
    local controller_mtp_result = send_cwmp_message(
        serial_number,
        build_add_object_xml("Device.LocalAgent.Controller." .. controller_instance .. ".MTP."),
        2, true
    )
    if controller_mtp_result["error_message"] ~= nil or controller_mtp_result.instance_number == 0 then
        print("SN: " .. serial_number .. " | failed to add controller MTP | " .. controller_mtp_result["error_message"])
        return
    end
    local controller_mtp_instance = controller_mtp_result.instance_number

    -- 5. Bootstrap USP over plain MQTT and point it at this controller
    local bootstrap_result = send_cwmp_message(serial_number, build_set_parameter_values_xml({
        { name = "Device.LocalAgent.MTP." .. mtp_instance .. ".Enable", value = "1", type = "xsd:boolean" },
        { name = "Device.LocalAgent.MTP." .. mtp_instance .. ".Alias", value = CONTROLLER_ALIAS, type = "xsd:string" },
        { name = "Device.LocalAgent.MTP." .. mtp_instance .. ".Protocol", value = "MQTT", type = "xsd:string" },
        { name = "Device.LocalAgent.MTP." .. mtp_instance .. ".MQTT.Reference", value = "Device.MQTT.Client." .. mqtt_instance, type = "xsd:string" },
        { name = "Device.LocalAgent.MTP." .. mtp_instance .. ".MQTT.ResponseTopicConfigured", value = "oktopus/usp/v1/agent/" .. usp_agent_endpoint_id, type = "xsd:string" },
        { name = "Device.LocalAgent.Controller." .. controller_instance .. ".Enable", value = "1", type = "xsd:boolean" },
        { name = "Device.LocalAgent.Controller." .. controller_instance .. ".Alias", value = CONTROLLER_ALIAS, type = "xsd:string" },
        { name = "Device.LocalAgent.Controller." .. controller_instance .. ".EndpointID", value = CONTROLLER_ENDPOINT_ID, type = "xsd:string" },
        { name = "Device.LocalAgent.Controller." .. controller_instance .. ".AssignedRole", value = "Device.LocalAgent.ControllerTrust.Role.1", type = "xsd:string" },
        { name = "Device.LocalAgent.Controller." .. controller_instance .. ".MTP." .. controller_mtp_instance .. ".Enable", value = "1", type = "xsd:boolean" },
        { name = "Device.LocalAgent.Controller." .. controller_instance .. ".MTP." .. controller_mtp_instance .. ".Alias", value = CONTROLLER_ALIAS, type = "xsd:string" },
        { name = "Device.LocalAgent.Controller." .. controller_instance .. ".MTP." .. controller_mtp_instance .. ".Protocol", value = "MQTT", type = "xsd:string" },
        { name = "Device.LocalAgent.Controller." .. controller_instance .. ".MTP." .. controller_mtp_instance .. ".MQTT.Reference", value = "Device.MQTT.Client." .. mqtt_instance, type = "xsd:string" },
        { name = "Device.LocalAgent.Controller." .. controller_instance .. ".MTP." .. controller_mtp_instance .. ".MQTT.Topic", value = "oktopus/usp/v1/notify/" .. usp_agent_endpoint_id, type = "xsd:string" },
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".Enable", value = "1", type = "xsd:boolean" },
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".Alias", value = CONTROLLER_ALIAS, type = "xsd:string" },
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".BrokerAddress", value = MQTT_BROKER_ADDRESS, type = "xsd:string" },
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".BrokerPort", value = tostring(MQTT_BROKER_PORT), type = "xsd:unsignedInt" },
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".Username", value = credential_result["username"], type = "xsd:string" },
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".Password", value = credential_result["password"], type = "xsd:string" },
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".TransportProtocol", value = TRANSPORT_PROTOCOL, type = "xsd:string" },
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".ProtocolVersion", value = "5.0", type = "xsd:string" },
        { name = "Device.LocalAgent.X_ZYXEL_Enable", value = "1", type = "xsd:boolean" },
    }), 1, true)
    if type(bootstrap_result) == "table" or bootstrap_result == false then
        print("SN: " .. serial_number .. " | failed to set USP bootstrap parameters | " .. bootstrap_result["error_message"])
        return
    end

    -- 6. Wait for the CPE to show up connected over USP before going further
    if not is_device_connected_to_usp(usp_agent_endpoint_id) then
        print("SN: " .. serial_number .. " | device did not connect over USP, aborting")
        return
    end
    print("SN: " .. serial_number .. " | connected over USP (plain MQTT)")

    -- 7. Trust the broker's CA certificate before switching to TLS
    local cert_result = send_usp_message(usp_agent_endpoint_id, [[{
    "header": { "msg_id": "]] .. generate_random_string(8) .. [[", "msg_type": 6 },
    "body": {
        "request": {
            "operate": {
                "command": "Device.DeviceInfo.X_ZYXEL_SSLCAFile.Download()",
                "input_args": { "URL": "]] .. CA_CERTIFICATE_URL .. [[" },
                "send_resp": true
            }
        }
    }
}]])
    if cert_result["error_message"] ~= nil then
        print("SN: " .. serial_number .. " | failed to add CA certificate | " .. cert_result["error_message"])
        return
    end

    -- 8. Point the MQTT client at the TLS port and briefly flip X_ZYXEL_Enable to reload the config
    local tls_result = send_cwmp_message(serial_number, build_set_parameter_values_xml({
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".BrokerPort", value = tostring(MQTT_BROKER_TLS_PORT), type = "xsd:unsignedInt" },
        { name = "Device.MQTT.Client." .. mqtt_instance .. ".TransportProtocol", value = TRANSPORT_PROTOCOL_ENCRYPTED, type = "xsd:string" },
        { name = "Device.LocalAgent.X_ZYXEL_Enable", value = "0", type = "xsd:boolean" },
    }), 1, true)
    if type(tls_result) == "table" or tls_result == false then
        print("SN: " .. serial_number .. " | failed to switch MQTT client to TLS | " .. tls_result["error_message"])
        return
    end

    local reenable_result = send_cwmp_message(serial_number, build_set_zyxel_usp_enable_xml(true), 1, true)
    if type(reenable_result) == "table" or reenable_result == false then
        print("SN: " .. serial_number .. " | failed to re-enable USP | " .. reenable_result["error_message"])
        return
    end
    print("SN: " .. serial_number .. " | migrated to USP over TLS")

    -- 9. Once USP over TLS is confirmed, disable CWMP and persist the config to survive a reboot
    sleep(5)
    local disable_cwmp_result = send_usp_message(usp_agent_endpoint_id, [[{
    "header": { "msg_id": "]] .. generate_random_string(8) .. [[", "msg_type": 4 },
    "body": {
        "request": {
            "set": {
                "allow_partial": true,
                "update_objs": [
                    { "obj_path": "Device.ManagementServer.", "param_settings": [
                        { "param": "EnableCWMP", "value": "false", "required": true }
                    ]}
                ]
            }
        }
    }
}]])
    if disable_cwmp_result["error_message"] ~= nil then
        print("SN: " .. serial_number .. " | failed to disable CWMP | " .. disable_cwmp_result["error_message"])
        return
    end

    send_usp_message(usp_agent_endpoint_id, [[{
    "header": { "msg_id": "]] .. generate_random_string(8) .. [[", "msg_type": 4 },
    "body": {
        "request": {
            "set": {
                "allow_partial": true,
                "update_objs": [
                    { "obj_path": "Device.ManagementServer.", "param_settings": [
                        { "param": "X_ZYXEL_ROMD_Action", "value": "1", "required": true }
                    ]}
                ]
            }
        }
    }
}]]) -- Zyxel-specific: persist the current config to ROM-D so it survives a reboot

    if remove_cwmp_side(serial_number) then
        print("SN: " .. serial_number .. " | migration complete, TR-069 side removed")
    end
end

-- Runs the migration for every CPE the next time it sends a CWMP event (e.g. Inform)
listen_to_cwmp_event("*", "*", function(cwmp_event)
    migrate_cpe_to_usp(cwmp_event.serial_number)
end, 10, true)
```

{% hint style="info" %}
This flow is vendor-specific in a few places — namely the `X_ZYXEL_Enable` and `X_ZYXEL_ROMD_Action` parameters, and the CA certificate download command. Other CPE vendors with an on-board USP agent typically expose an equivalent enable flag and a way to download/trust a CA certificate; adjust those parameter paths to match your CPE's data model.
{% endhint %}

### Provision USP settings across an existing fleet

Once devices are on USP, a common pattern is a script that walks every device with [get\_all\_devices()](scripts.md#get_all_devices) and applies a USP configuration if it isn't already present — useful for periodically rolling out a new setting to a whole fleet.

Both examples write MQTT topics that must carry the USP Agent Endpoint ID, so they use `device.usp_endpoint_id` — `device.sn` is the serial number — and only touch devices whose TR-369 connection is online (`usp_online`).

{% tabs %}
{% tab title="Bulk Data Collection" %}
Creates (idempotently) a `Device.BulkData.Profile.` that periodically publishes device data over MQTT, then enables it.

```lua
-- ---- Fill in with your own environment settings ----
local BULK_DATA_PROFILE_NAME = "USP MQTT Profile 1"
local MQTT_CLIENT_REFERENCE = "Device.MQTT.Client.1"
local REPORTING_INTERVAL_SECONDS = "300"
-- ------------------------------------------------------

local function build_get_bulk_data_profile_msg()
    return [[{
    "header": { "msg_id": "]] .. generate_random_string(8) .. [[", "msg_type": 1 },
    "body": { "request": { "get": {
        "paramPaths": ["Device.BulkData.Profile.[Name==]] .. BULK_DATA_PROFILE_NAME .. [[]."]
    }}}
}]]
end

local function build_add_bulk_data_profile_msg(usp_agent_endpoint_id)
    return [[{
    "header": { "msg_id": "]] .. generate_random_string(8) .. [[", "msg_type": 8 },
    "body": {
        "request": {
            "add": {
                "allow_partial": true,
                "create_objs": [
                    {
                        "obj_path": "Device.BulkData.Profile.",
                        "param_settings": [
                            { "param": "EncodingType", "value": "JSON", "required": true },
                            { "param": "Name", "value": "]] .. BULK_DATA_PROFILE_NAME .. [[", "required": true },
                            { "param": "ReportingInterval", "value": "]] .. REPORTING_INTERVAL_SECONDS .. [[", "required": true },
                            { "param": "Protocol", "value": "MQTT", "required": true },
                            { "param": "MQTT.PublishTopic", "value": "oktopus/usp/v1/bulkdata/]] .. usp_agent_endpoint_id .. [[", "required": true },
                            { "param": "MQTT.Reference", "value": "]] .. MQTT_CLIENT_REFERENCE .. [[", "required": true },
                            { "param": "MQTT.PublishQoS", "value": "0", "required": true }
                        ]
                    },
                    {
                        "obj_path": "Device.BulkData.Profile.[Name==]] .. BULK_DATA_PROFILE_NAME .. [[].Parameter.",
                        "param_settings": [
                            { "param": "Name", "value": "Hosts", "required": true },
                            { "param": "Reference", "value": "Device.Hosts.Host.*.", "required": true }
                        ]
                    }
                ]
            }
        }
    }
}]]
end

local uspEnableBulkDataCollection = [[{
    "header": { "msg_id": "]] .. generate_random_string(8) .. [[", "msg_type": 4 },
    "body": {
        "request": {
            "set": {
                "allow_partial": true,
                "update_objs": [
                    { "obj_path": "Device.BulkData.", "param_settings": [
                        { "param": "Enable", "value": "true", "required": true }
                    ]},
                    { "obj_path": "Device.BulkData.Profile.[Name==]] .. BULK_DATA_PROFILE_NAME .. [[].", "param_settings": [
                        { "param": "Enable", "value": "true", "required": true }
                    ]}
                ]
            }
        }
    }
}]]

local devices = get_all_devices()
for i = 1, #devices do
    local device = devices[i]
    if device.usp_online then -- TR-369 connection online
        -- topics carry the Endpoint ID, not the serial number in device.sn
        local usp_agent_endpoint_id = device.usp_endpoint_id

        local profile = send_usp_message(usp_agent_endpoint_id, build_get_bulk_data_profile_msg())
        local already_provisioned = profile["error_message"] == nil and next(profile) ~= nil

        if already_provisioned then
            print("SN: " .. usp_agent_endpoint_id .. " | bulk data profile already present")
        else
            local add_result = send_usp_message(usp_agent_endpoint_id, build_add_bulk_data_profile_msg(usp_agent_endpoint_id))
            if add_result["error_message"] ~= nil then
                print("SN: " .. usp_agent_endpoint_id .. " | failed to add bulk data profile | " .. add_result["error_message"])
            else
                local enable_result = send_usp_message(usp_agent_endpoint_id, uspEnableBulkDataCollection)
                if enable_result["error_message"] ~= nil then
                    print("SN: " .. usp_agent_endpoint_id .. " | failed to enable bulk data collection | " .. enable_result["error_message"])
                else
                    print("SN: " .. usp_agent_endpoint_id .. " | bulk data collection enabled")
                end
            end
        end
    end
end
```
{% endtab %}

{% tab title="Notification Subscriptions" %}
Replaces the existing subscriptions with a standard set — one for operation-complete notifications on diagnostics, and one for transfer-complete events — and points them at this controller's MQTT notify topic. The subscriptions the platform keeps on the device are left alone (see [Subscriptions kept by the platform](scripts.md#subscriptions-kept-by-the-platform)).

```lua
local uspDeleteMsg = [[{
    "header": { "msg_id": "]] .. generate_random_string(8) .. [[", "msg_type": 10 },
    "body": { "request": { "delete": {
        "allow_partial": true,
        "obj_paths": ["Device.LocalAgent.Subscription.[ID!=\"oktopus-extra-fields\"&&ID!=\"oktopus-operation-complete\"&&ID!=\"oktopus-boot\"]."]
    }}}
}]]

local uspAddMsg = [[{
    "header": { "msg_id": "]] .. generate_random_string(8) .. [[", "msg_type": 8 },
    "body": {
        "request": {
            "add": {
                "allow_partial": true,
                "create_objs": [
                    {
                        "obj_path": "Device.LocalAgent.Subscription.",
                        "param_settings": [
                            { "param": "NotifType", "value": "OperationComplete", "required": true },
                            { "param": "Persistent", "value": "1", "required": true },
                            { "param": "ReferenceList", "value": "Device.IP.Diagnostics.DownloadDiagnostics(),Device.IP.Diagnostics.UploadDiagnostics()", "required": true },
                            { "param": "NotifRetry", "value": "0", "required": true },
                            { "param": "Enable", "value": "1", "required": true }
                        ]
                    },
                    {
                        "obj_path": "Device.LocalAgent.Subscription.",
                        "param_settings": [
                            { "param": "NotifType", "value": "Event", "required": true },
                            { "param": "Persistent", "value": "1", "required": true },
                            { "param": "ReferenceList", "value": "Device.LocalAgent.TransferComplete!", "required": true },
                            { "param": "NotifRetry", "value": "0", "required": true },
                            { "param": "Enable", "value": "1", "required": true }
                        ]
                    }
                ]
            }
        }
    }
}]]

local function build_set_mqtt_notify_topic_msg(usp_agent_endpoint_id)
    return [[{
    "header": { "msg_id": "]] .. generate_random_string(8) .. [[", "msg_type": 4 },
    "body": {
        "request": {
            "set": {
                "allow_partial": true,
                "update_objs": [
                    { "obj_path": "Device.LocalAgent.Controller.1.MTP.1.MQTT.", "param_settings": [
                        { "param": "Topic", "value": "oktopus/usp/v1/notify/]] .. usp_agent_endpoint_id .. [[", "required": true }
                    ]}
                ]
            }
        }
    }
}]]
end

local devices = get_all_devices()
for i = 1, #devices do
    local device = devices[i]
    if device.usp_online then -- TR-369 connection online
        -- topics carry the Endpoint ID, not the serial number in device.sn
        local usp_agent_endpoint_id = device.usp_endpoint_id

        local topic_result = send_usp_message(usp_agent_endpoint_id, build_set_mqtt_notify_topic_msg(usp_agent_endpoint_id))
        if topic_result["error_message"] ~= nil then
            print("SN: " .. usp_agent_endpoint_id .. " | failed to set MQTT notify topic | " .. topic_result["error_message"])
            goto continue
        end

        local delete_result = send_usp_message(usp_agent_endpoint_id, uspDeleteMsg)
        if delete_result["error_message"] ~= nil then
            print("SN: " .. usp_agent_endpoint_id .. " | failed to delete old subscriptions | " .. delete_result["error_message"])
        end

        local add_result = send_usp_message(usp_agent_endpoint_id, uspAddMsg)
        if add_result["error_message"] ~= nil then
            print("SN: " .. usp_agent_endpoint_id .. " | failed to add subscriptions | " .. add_result["error_message"])
        else
            print("SN: " .. usp_agent_endpoint_id .. " | subscriptions provisioned")
        end

        ::continue::
    end
end
```
{% endtab %}
{% endtabs %}













<br>



