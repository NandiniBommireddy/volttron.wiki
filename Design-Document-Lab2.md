# Title: Extending HomeAssistant Driver to Support Write Access for Unsupported Devices.

## Context and Scope:

The HomeAssistant (HA) Driver currently supports read and write access for only two specific device types. Many devices integrated into HomeAssistant are read-only or unsupported for write operations due to differences in device capabilities, communication protocols, or lack of standardized APIs. This limitation restricts users from controlling a broader set of smart devices through the HA Driver.
This design proposes an extensible mechanism that enables write access for additional device types by extending the existing driver with new branches and helpers per type

VOLTTRON is an open-source platform for building energy management. It integrates with Home Assistant (HA) through a Home Assistant Driver located at: 
services/core/PlatformDriverAgent/platform_driver/interfaces/home_assistant.py 

The driver allows VOLTTRON to read any data point from any HA-controlled device via the HA REST API. According to the official documentation (docs/source/agent-framework/driver-framework/home-assistant/HomeAssistantDriver.rst): 
"Currently control (write access) is supported only for lights (state and brightness) and thermostats (state and temperature)." 
In practice, the codebase also supports input_boolean entities (turn on/off), but this is not documented. Users such as building energy managers, sustainability experts, and hobbyists need write access to additional device types (switches, covers, fans, locks, numeric entities) so that plug loads, blinds, fans, access control, and setpoints can be automated from VOLTTRON.

### In Scope:

* Extending write-access for: Switch (switch.) — US-1, PBI-1; Cover (cover.) — US-2, PBI-2; Fan (fan.) — US-3, PBI-3; Lock (lock.) — US-4, PBI-4; Numeric (input_number., number.) — US-5, PBI-5 
* Fixing the scrape logic bug in _scrape_all (line 240) — PBI-6 
* Improving error handling for all HA service calls — PBI-6
* Updating documentation — PBI-7, US-6 
* Updating tests — PBI-8, US-6 

### Out of Scope:

* Write support for other HA domains (e.g. media_player, camera) 
* Changing the Platform Driver framework or driver–Actuator contract 
* Custom UI or dashboard for the driver 
* Fine-grained per-user authorization in the driver 

## Goals and Non-Goals

### Goals:

* Support write access for switches, covers, fans, locks, and numeric entities via the HA REST API. 
* Preserve the Interface contract (configure, get_point, set_point, scrape_all, revert_point, revert_all). 
* Correct the scrape logic bug so entity type is not misclassified. 
* Use consistent error handling (shared helper, logging, raise on non-200). 
* Update documentation with supported entities and registry examples. 
* Add unit and integration tests; run without live HA where possible. 

### Non-Goals:

* Custom scheduling inside the driver (stays with Actuator). 
* Supporting every HA domain; only the device types in User Stories/PBIs. 
* Changing the registry file format beyond new entity types and examples. 

### Proposed Design:

3.1 Current Architecture (from codebase)

The Home Assistant driver lives in home_assistant.py:

* Interface class
Interface(BasicRevert, BaseInterface): The driver inherits from these base classes. It uses _set_point and _scrape_all for its core logic; BasicRevert adds revert behavior via a tracker.
configure
configure: Reads HA connection settings (IP, access token, port) from config, then parses the registry JSON and creates one HomeAssistantRegister per point (with entity_id, entity_point, type, point name).
* get_point
get_point: Finds the register for the point, fetches data from HA for that entity, and returns either the state or the requested attribute.
* _set_point
_set_point: Verifies the point is writable, stores the value on the register, then branches by entity type (light, input_boolean, climate) and entity_point to call the right helper. Most helpers use _post_method; set_input_boolean uses requests.post and print() instead.
* _scrape_all
_scrape_all: Loops over all registers, fetches HA data for each entity, and branches by entity type to convert HA state/attributes into VOLTTRON values. Bug at line 240: The condition "light." or "input_boolean." in entity_id is wrong due to operator precedence; it should be "light." in entity_id or "input_boolean." in entity_id.

get_entity_data (existing):

    def get_entity_data(self, point_name):
        headers = {"Authorization": f"Bearer {self.access_token}", "Content-Type": "application/json"}
        url = f"http://{self.ip_address}:{self.port}/api/states/{point_name}"
        response = requests.get(url, headers=headers)
        if response.status_code == 200:
            return response.json()
        else:
            _log.error(...)
            raise Exception(...)

_scrape_all loop (simplified):

    def _scrape_all(self):
        result = {}
        for register in read_registers + write_registers:
            entity_id = register.entity_id
            entity_point = register.entity_point
            entity_data = self.get_entity_data(entity_id)
            if "climate." in entity_id:
                # map state off/heat/cool/auto → 0/2/3/4; else read attributes
            elif "light." in entity_id or "input_boolean." in entity_id:
                # map state on/off → 1/0; else read attributes
            elif "switch." in entity_id:
                # (new) same as light for state
            else:
                # generic: state or attribute
            result[register.point_name] = register.value
        return result

Current _set_point structure (simplified):

    def _set_point(self, point_name, value):
        register = self.get_register_by_name(point_name)
        if register.read_only:
            raise IOError("Trying to write to a point configured read only: " + point_name)
        register.value = register.reg_type(value)
        entity_point = register.entity_point
        if "light." in register.entity_id:
            # state → turn_on_lights / turn_off_lights; brightness → change_brightness
        elif "input_boolean." in register.entity_id:
            # state → set_input_boolean(..., "on" | "off")
        elif "climate." in register.entity_id:
            # state → change_thermostat_mode; temperature → set_thermostat_temperature
        else:
            raise ValueError("Unsupported entity_id: ...")
        return register.value

Shared _post_method (existing):

    def _post_method(url, headers, data, operation_description):
        try:
            response = requests.post(url, headers=headers, json=data)
            if response.status_code == 200:
                _log.info(f"Success: {operation_description}")
            else:
                err = f"Failed to {operation_description}. Status code: {response.status_code}. Response: {response.text}"
                _log.error(err)
                raise Exception(err)
        except requests.RequestException as e:
            err = f"Error when attempting - {operation_description} : {e}"
            _log.error(err)
            raise Exception(err)

3.2 Proposed Design: Extend-in-Place

Add new entity-prefix branches in _set_point and _scrape_all and new helper methods calling the HA REST API. No change to Interface API or registry schema.

3.2.1 Switch (US-1, PBI-1)

* Helpers
Two new methods: turn_on_switch and turn_off_switch. Each sends a POST to the matching HA service and includes the entity_id.
* _set_point
When the point is a switch: support only the "state" point, where 1 = on and 0 = off. Reject any other value. Use _post_method for the request.
* _scrape_all
When the point is a switch: map HA’s "on"/"off" to 1/0. For other points, read from attributes.
* Registry
Same format as today. Example: Entity ID = switch.living_room, Entity Point = state, Volttron Point Name = switch_state, Writable = true, Type = int.

New helper methods:

    def turn_on_switch(self, entity_id):
        url = f"http://{self.ip_address}:{self.port}/api/services/switch/turn_on"
        headers = {"Authorization": f"Bearer {self.access_token}", "Content-Type": "application/json"}
        payload = {"entity_id": entity_id}
        _post_method(url, headers, payload, f"turn on {entity_id}")

    def turn_off_switch(self, entity_id):
        url = f"http://{self.ip_address}:{self.port}/api/services/switch/turn_off"
        headers = {"Authorization": f"Bearer {self.access_token}", "Content-Type": "application/json"}
        payload = {"entity_id": entity_id}
        _post_method(url, headers, payload, f"turn off {entity_id}")

_set_point branch for switch:

    elif "switch." in register.entity_id:
        if entity_point == "state":
            if isinstance(register.value, int) and register.value in [0, 1]:
                if register.value == 1:
                    self.turn_on_switch(register.entity_id)
                else:
                    self.turn_off_switch(register.entity_id)
            else:
                raise ValueError("State value for switch should be 0 or 1")
        else:
            raise ValueError(f"Unsupported entity_point {entity_point} for switch")

_scrape_all branch for switch:

    elif "switch." in entity_id:
        if entity_point == "state":
            state = entity_data.get("state", None)
            if state == "on":
                register.value = 1
                result[register.point_name] = 1
            elif state == "off":
                register.value = 0
                result[register.point_name] = 0
        else:
            attribute = entity_data.get("attributes", {}).get(entity_point, 0)
            register.value = attribute
            result[register.point_name] = attribute

Example registry entry for switch:

    {
        "Entity ID": "switch.living_room",
        "Entity Point": "state",
        "Volttron Point Name": "switch_state",
        "Units": "On / Off",
        "Units Details": "0: off, 1: on",
        "Writable": true,
        "Starting Value": 0,
        "Type": "int",
        "Notes": "Smart plug or switch"
    }

3.2.2 Cover (US-2, PBI-2)

  * Helpers
Add four helpers: open_cover, close_cover, stop_cover, set_cover_position. set_cover_position takes a position value 0–100.
* _set_point
For cover entities, support two points:
state → call open, close, or stop
position → call set_cover_position with the value (0–100)
* _scrape_all
For cover entities, read HA’s state and current_position and map them into the same format (e.g. state as a number, position 0–100).

Cover helper and _set_point branch:

    def set_cover_position(self, entity_id, position):
        url = f"http://{self.ip_address}:{self.port}/api/services/cover/set_cover_position"
        headers = {"Authorization": f"Bearer {self.access_token}", "Content-Type": "application/json"}
        payload = {"entity_id": entity_id, "position": position}
        _post_method(url, headers, payload, f"set cover position of {entity_id} to {position}")

    elif "cover." in register.entity_id:
        if entity_point == "state":
            # Map value to open/close/stop; call open_cover, close_cover, or stop_cover
        elif entity_point == "position":
            if 0 <= register.value <= 100:
                self.set_cover_position(register.entity_id, register.value)

3.2.3 Fan (US-3, PBI-3)

  - Helpers: turn_on_fan(entity_id, percentage=None), turn_off_fan(entity_id).
  - _set_point: fan.*; state on/off; percentage 0–100.
  - _scrape_all: state and percentage from attributes; on/off → 1/0.

3.2.4 Lock (US-4, PBI-4)

  - Helpers: lock_entity(entity_id), unlock_entity(entity_id) — POST to lock/lock and lock/unlock.
  - _set_point: lock.*; state 1 → lock, 0 → unlock.
  - _scrape_all: state "locked"/"unlocked" → consistent value.

Lock helpers:

    def lock_entity(self, entity_id):
        url = f"http://{self.ip_address}:{self.port}/api/services/lock/lock"
        headers = {"Authorization": f"Bearer {self.access_token}", "Content-Type": "application/json"}
        _post_method(url, headers, {"entity_id": entity_id}, f"lock {entity_id}")

    def unlock_entity(self, entity_id):
        url = f"http://{self.ip_address}:{self.port}/api/services/lock/unlock"
        headers = {"Authorization": f"Bearer {self.access_token}", "Content-Type": "application/json"}
        _post_method(url, headers, {"entity_id": entity_id}, f"unlock {entity_id}")

3.2.5 Numeric (US-5, PBI-5)

  - Helpers: set_input_number(entity_id, value), set_number(entity_id, value) — input_number/set_value, number/set_value; optional min/max from attributes.
  - _set_point: input_number.* and number.*; entity_point value.
  - _scrape_all: read state/value; return numeric.

3.2.6 Scrape Logic Bug Fix (PBI-6)

  - Replace: elif "light." or "input_boolean." in entity_id:
    With: elif "light." in entity_id or "input_boolean." in entity_id:
  - Effect: Only light and input_boolean use that branch; others use else or new branches.
  - Test: Regression test with switch entity; verify not treated as light.

Before (bug):

    elif "light." or "input_boolean." in entity_id:
        if entity_point == "state":
            state = entity_data.get("state", None)

After (corrected): 

    elif "light." in entity_id or "input_boolean." in entity_id:
        if entity_point == "state":
            state = entity_data.get("state", None)

3.2.7 Error Handling (PBI-6)

  - Refactor set_input_boolean to use _post_method; remove print(); raise on non-200.

Before:

    def set_input_boolean(self, entity_id, state):
        service = 'turn_on' if state == 'on' else 'turn_off'
        url = f"http://{self.ip_address}:{self.port}/api/services/input_boolean/{service}"
        headers = {"Authorization": f"Bearer {self.access_token}", "Content-Type": "application/json"}
        payload = {"entity_id": entity_id}
        response = requests.post(url, headers=headers, json=payload)
        if response.status_code == 200:
            print(f"Successfully set {entity_id} to {state}")
        else:
            print(f"Failed to set {entity_id} to {state}: {response.text}")

After:

    def set_input_boolean(self, entity_id, state):
        service = 'turn_on' if state == 'on' else 'turn_off'
        url = f"http://{self.ip_address}:{self.port}/api/services/input_boolean/{service}"
        headers = {"Authorization": f"Bearer {self.access_token}", "Content-Type": "application/json"}
        payload = {"entity_id": entity_id}
        _post_method(url, headers, payload, f"set {entity_id} to {state}")

3.3 Documentation and Tests (PBI-7, PBI-8, US-6)

  - Documentation: Update HomeAssistantDriver.rst — list writable entities, one registry example per type, limitations.
  - Integration test: At least one for switch (like input_boolean); document HA helper/entity if needed.
  - Test setup: Document minimal HA config and how to skip integration tests when HA unavailable.


## Alternatives Considered:

### Alternative A: Extend-in-Place (Chosen)

  - Add elif branches and helpers in the same Interface class.
  - Pros: Minimal change, consistent style, easy to review and test.
  - Cons: _set_point and _scrape_all get longer.

### Alternative B: Handler Registry / Strategy Pattern

Instead of one long if/elif chain, we introduce:
 Handlers - One small class (or object) per entity type (e.g. SwitchHandler, CoverHandler). Each handler knows how to:
    * set_point for that type (e.g. given register and value, call the right HA service).
    * scrape for that type (e.g. given entity_data and register, return the value for result[point_name]).
 A registry (mapping) — e.g. a dict from entity prefix to handler:
    * "light." → LightHandler
    * "switch." → SwitchHandler
    * "cover." → CoverHandler
       etc.
 _set_point and scrape_all — No long if/elif. They just:
    * Figure out the prefix from register.entity_id (e.g. "switch.").
    * Look up the handler in the registry.
    * Call handler.set_point(register, value) or handler.scrape(register, entity_data) and put the result in result[register.point_name].
So “which entity type?” is decided by the registry, and “what to do?” is in the handler, not in a big branch.

**Pros (in detail)**

* Modular: Each domain (switch, cover, fan, lock, numeric) lives in its own handler. To add a new domain you add a new handler class and one line in the registry; you don’t touch the core _set_point / _scrape_all logic.
* Scales to many types: With 10 or 20 entity types, the main methods stay short; the complexity is spread across many small handler classes.
* Testable in isolation: You can unit-test SwitchHandler.set_point and SwitchHandler.scrape without building the whole Interface.

**Cons (in detail)**

* Bigger refactor: We’d have to:
* Introduce a handler abstraction and a way to get the “prefix” from entity_id.
* Move or rewrite existing logic (light, input_boolean, climate) into handlers so everything goes through the same path. That’s a larger change than just adding a few branches.
* Different from the rest of the codebase: Other drivers (modbus, bacnet, fakedriver, etc.) don’t use this pattern. This driver would be the only one with a handler registry, so maintainers have to learn a new structure.
* More moving parts: Handlers need access to connection info (ip, port, token) and to _post_method. That’s doable (e.g. pass self or a context object) but adds design and wiring.

### Alternative C: Config-driven service mapping

What it is:

The registry or driver config would describe how to call HA for each entity type, instead of hardcoding it in Python. For example, the registry could have (per point or per type):
  * HA service — e.g. switch/turn_on, cover/set_cover_position.
  * Payload shape — e.g. {"entity_id": "<entity_id>", "position": "<value>"}.
The driver would then be generic:

  * _set_point: Look up the register, read “service” and “payload template” from config, substitute entity_id and value into the template, and       do a single generic POST (e.g. always POST /api/services/{domain}/{service} with that payload).
  * _scrape_all: Similarly, config could describe how to read state/attributes (e.g. “use state” or “use attributes.position”). The driver  would have minimal branching; behavior would be driven by config.
So “what to POST” and “how to interpret the response” would come from configuration, not from if/elif or handler classes.

**Pros (in detail)**

* Flexible: In theory, new HA services or payloads could be supported by changing config (e.g. adding a new template) without changing Python. Good if HA adds many new domains or we want power users to define custom mappings.

**Cons (in detail)**

* Validation and safety: We’d have to validate that:
* Service names are allowed (e.g. only switch/turn_on, switch/turn_off, …) so users can’t call arbitrary HA APIs.
* Payload templates are safe (no injection of extra keys or paths).
Type and value constraints (e.g. switch state 0/1, position 0–100) would still need to be expressed and enforced somewhere (config schema or code).
* Registry doesn’t support it today: The current registry has Entity ID, Entity Point, Volttron Point Name, Writable, Type, etc. It does not have “HA service” or “payload template.” So we’d have to:
* Extend the schema.
* Migrate or document config for existing and new devices.
* Possibly change how the Platform Driver or other tools handle the registry.
* Complexity for simple cases: For “switch on/off” we’d need to express “value 0 → turn_off, value 1 → turn_on” in config (e.g. two services or a value map). That can get messy compared to a few lines of Python.
* Scrape side: HA response shape differs by domain (state string, attributes, nested objects). A fully config-driven scrape would need a way to describe “where to read the value” (e.g. JSON path or “state” vs “attributes.x”). That’s more design and more validation.

Why didn't we choose it?

We’d need to design and validate a new config schema, handle backward compatibility, and still write logic for value mapping and validation. For a fixed set of entity types, the current registry plus a bit of code is simpler and safer.

 ** (Alternative A) is simpler and safer. We can revisit C if we later need to support many arbitrary HA services without code changes.

Risks and TradeOffs

**Risks:**

* HA API changes
Home Assistant may change its REST API endpoints or service names in future versions. We will rely on official HA documentation, cover behavior with unit tests, and add compatibility handling later if the API changes.
* Scrape bug
The incorrect condition in scrape_all causes every entity to be treated as a light or input_boolean until fixed. We will fix this early in the sprint and add a regression test (for example, ensuring a switch entity is not treated as a light) so the bug does not return.
* Testing without live HA
CI or developers may not have a real Home Assistant instance. We will use mocks for unit tests (e.g. mocking get_entity_data and post_method) and document how to skip or conditionally run integration tests when HA is unavailable.

**Tradeoffs:**

* Extend-in-place vs handler pattern
We chose to extend the current driver in place (adding more elif branches and helpers in the same file) instead of introducing a handler or strategy pattern. This keeps the change small and easy to ship now; we accept that we may refactor to a handler-based design later if we add many more entity types.
* Documentation
Each implementer can add a registry example for their entity type; one person (e.g. the owner of PBI-7) will consolidate these into the main driver documentation. We accept this coordination so there is a single, consistent source of truth for users.

Error handling:  We use the shared post_method and raise exceptions on failure instead of using print or failing silently. This makes failures visible to the Platform Driver and Actuator so they can handle or report errors; we accept that callers must handle these exceptions.

​​6. Open Questions:

  1. Permissions: driver vs higher-level agent for building manager vs resident?
  2. Cover/fan: support tilt, oscillation, presets in v1 or minimal set only? Recommendation: minimal first.

References:

  - Home Assistant Driver: services/core/PlatformDriverAgent/platform_driver/interfaces/home_assistant.py
  - Driver docs: docs/source/agent-framework/driver-framework/home-assistant/HomeAssistantDriver.rst
  - Platform Driver: docs/source/agent-framework/driver-framework/platform-driver/platform-driver.rst
  - Driver framework: services/core/PlatformDriverAgent/platform_driver/interfaces/__init__.py
  - HA REST API: https://developers.home-assistant.io/docs/api/rest/
  - Sprint 1 Requirements: team backlog and CS5500_Project artifacts




