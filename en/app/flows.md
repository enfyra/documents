# Flows - UI Guide

Flows are managed from **Settings > Flows** in the sidebar.

## Flow List

The list page shows all flows as cards with:
- Flow name and description
- Trigger type badge (Schedule, Manual)
- Status toggle (Active/Inactive)
- Step count and timeout
- Click a card to open the flow editor

**Actions:**
- **Create Flow** button (top right) — opens create form
- **Toggle switch** on each card — enable/disable flow without opening
- **Delete** button — remove flow (with confirmation)

## Create Flow

The create form collects:
- **Name** — unique flow identifier
- **Description** — what the flow does
- **Trigger Type** — select from Schedule, Manual
- **Trigger Config** — auto-generated fields based on trigger type
- **Timeout** — max execution time in ms

After saving, you are redirected to the flow editor.

## Flow Editor

The editor uses four top-level tabs inside `CommonPanel` (`?tab=...`): **Settings**, **Steps**, **Triggers**, and **History**. Switch tabs without losing unsaved edits; **Run Now** runs the flow manually from the header actions, and both SQL `id` and MongoDB `_id` flow/step identifiers are supported across triggers, branches, and history inspection.

### Settings

Edit flow name, description, timeout, and enabled status, then click **Save** in the header to persist changes.

### Steps

Visual flow canvas powered by Vue Flow (`FlowCanvas`) showing:
- **Trigger node** (amber) at the top — shows configured trigger summary
- **Root step nodes** connected vertically in center — sequential execution
- **Condition nodes** split recursively into **True branch** (green edges) and **False branch** (red edges), supporting nested conditions inside branches
- **Branch badges** on step nodes show which branch they belong to (green "true" / red "false")
- **"Add Step" node** (dashed) at the bottom — click to add a new step

**Click any step node** to open the step editor drawer.

### Triggers

Configure schedule cron/timezone or manual trigger settings dedicated to the flow.

### History

Shows recent flow runs with:
- Status badge (pending, running, completed, failed, cancelled)
- Start time
- Duration
- **Reload** action to refresh the list
- **Click any execution** to open detail drawer showing:
  - Status, duration, start/complete times
  - Which step the flow stopped at (with reason if failed)
  - List of completed steps
  - Error message and stack trace if failed

## Step Editor Drawer

Opens when clicking a step node or "Add Step". Fields:

- **Key** — unique identifier used in data chain (`@FLOW.<key>`)
- **Order** — execution sequence number
- **Timeout** — per-step timeout in ms
- **Type** — Script or Condition
- **Source code** — Code editor for the step. Use template syntax: `@FLOW_PAYLOAD`, `@FLOW_LAST`, `@FLOW.<key>`, `#table_name`, `@HELPERS`, `@FETCH`, `@TRIGGER`, `@LOGS`. A Condition step must return a real boolean; the editor blocks saving when the source returns an object, array, string, number, `null`, `undefined`, or nothing at all.
- **On Error** — Stop flow / Skip step / Retry
- **Retries** — number of retry attempts (shown when On Error = Retry)
- **Parent Condition** — dropdown to assign step to a condition's branch (shown when flow has condition steps)
- **Branch** — True or False (shown when Parent Condition selected)

### Test Button

Click **Test** to run the step immediately without saving. The result appears inline:
- **Success**: green checkmark + duration + result preview (read-only)
- **Failure**: red X + error message

This lets you verify step logic before committing changes.

### Actions
- **Delete** — remove the step (shown only when editing existing step)
- **Cancel** — close drawer without saving
- **Create/Update** — save the step

## URL State

Opening a step drawer or execution detail adds query parameters to the URL (`?editStep=...` or `?exec=...`). This means:
- Browser back button closes the drawer
- Direct links to specific step editors work
- Page refresh preserves drawer state

## Working Inside a Script Step

Every flow step is script-only. Condition steps exist only to branch. Do the work with the script context:

| Need | Use |
|------|-----|
| Read records | `await #table_name.find({ filter, fields, limit, sort })` |
| Create / update / delete | `await #table_name.create/update/delete({ ... })` |
| Call an external API | `await @FETCH(url, options)` |
| Wait before the next action | `await @HELPERS.$sleep(5000)` |
| Start another flow | `await @TRIGGER('flow-name', payload)` |
| Write execution output | `@LOGS(message, details?)` |

## Template Syntax Quick Reference

Use these macros in Script and Condition step code. They are auto-transpiled to `$ctx` syntax when saved.

| Write this | Gets converted to |
|-----------|-------------------|
| `@FLOW_PAYLOAD` | `$ctx.$flow.$payload` |
| `@TRIGGER` | `$ctx.$trigger` (trigger flows from handlers) |
| `@FLOW_LAST` | `$ctx.$flow.$last` |
| `@FLOW.step_key` | `$ctx.$flow.step_key` |
| `@FLOW_META` | `$ctx.$flow.$meta` |
| `#enfyra_user` | `$ctx.$repos.enfyra_user` |
| `@HELPERS` | `$ctx.$helpers` |
| `@TRIGGER(...)` | Trigger another flow from handler |
| `@USER` | `$ctx.$user` |
| `@THROW404(message)` | `$ctx.$throw.http(404, message)` |
| `%dayjs` | `$ctx.$pkgs.dayjs` |

### Example

```javascript
// In a script step:
const user = await #enfyra_user.find({
  filter: { email: { _eq: @FLOW_PAYLOAD.email } },
  limit: 1
});
if (!user.data[0]) @THROW404('User not found');
return user.data[0];
```
