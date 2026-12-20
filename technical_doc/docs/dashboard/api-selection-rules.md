# Dashboard API selection rules

How dashboard filters (machines, operators, Units, Machine Groups) are sent to the report APIs.

## Rules

1. **Select all sends `ALL`, never the ids.** When the whole list is selected, the request carries
   `machine=ALL` / `operator=ALL`. The browser never sends a long list of ids for "everything".
2. **A Unit / Machine Group limits the list through its own parameters.** `ALL` is sent together with
   `unit=1,2` and `machineGroup=5,6`; the server resolves the machines or operators in SQL.
3. **A partial selection sends its ids.**
4. **No selection means `ALL`** on the server (an empty or missing id parameter).
5. **The server enforces the Unit.** A user limited to some Units always gets those Units in `unit`;
   `ALL` never widens beyond them.
6. **A Unit with no machines or operators matches nothing** (`0`), not everything.

## Where it is implemented

| Part | Where |
| --- | --- |
| Rule 1-3 in the browser | `ChartDataService.selectionParam` (`machineSelection`, `operatorSelection`) |
| The full list a filter can select | `ChartDataService.machineUniverse` (set by `MachineScopeService`), `operatorUniverse` (OEE page) |
| Unit / Group query | `MachineScopeService.queryParams()` |
| Machines by Unit / Group on the server | `resolveMachineScope` in `infographicssvcs/src/modules/infographics/oee-available-time.ts` |
| Operators by Unit on the server | `InfographicsService.applyUnitToOperators` (operator = `ALL` and `unit` given; `employee.unitId`) |

## APIs that follow the rules

- OEE machine reports: month, day and machine wise reports, their breakups and idle details.
- OEE operator reports: operator wise report, breakup, available details, operator with idle time and its idle details.

## APIs still sending ids

These send ids even when everything is selected. Move them to the rules above once the server side of each
has been checked to accept `ALL` and a Unit / Group:

- Machine availability, day wise production report, IoT idle time, operator performance (`machineIds` / `operatorIds`).
- Idle Time dashboard and Production Report (home) detail requests.

## Adding a new filtered API

- Read the id parameter on the server with an `ALL` fallback, and resolve Unit / Group on the server.
- In the browser build the parameter with `selectionParam`, not with `join(',')` on the full list.
