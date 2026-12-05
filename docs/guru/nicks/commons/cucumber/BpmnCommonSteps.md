# BpmnCommonSteps

`guru.nicks.commons.cucumber.BpmnCommonSteps` — module `camunda-test-starter`.

Cucumber step-definition class for BPMN process tests: deploy a process definition from the classpath, start
instances with a business key, correlate messages, complete user tasks, and assert process state. Every step exists
in English (`@Given` / `@When` / `@Then`) and Russian (`@Дано` / `@Если` / `@То`) variants. Shared state (process
definition key, business key, `ProcessInstance`) lives in [BpmnCommonWorld](world/BpmnCommonWorld.md).

## Overview

- Deploy-and-start flow: `loadProcessDefinitionFromFile(...)`, `setProcessBusinessKey(...)`, `startProcess()` /
  `startProcessWithVariables(...)` — with built-in assertions that the process really started with the expected key.
- Message correlation: `sendMessageToProcess(...)` targets the process instance stored in the world.
- `processWaitsAt(...)` both asserts *and advances*: after checking `isWaitingAt(activityId)` it executes all pending
  jobs (boundary timers, async-before service tasks), silently ignoring `OptimisticLockingException`.
- User task completion: `userEntersValue(...)` fills in and completes the **last** user task of the business key.
- Assertions: `processNotEnded()` / `processEnded()`, `processVariableEquals(...)` / `processVariableEqualsNull(...)`,
  `processPassed(...)` (activities the process has visited).
- Gets `BpmnCommonWorld` injected via the Lombok-generated constructor — put the world on the Spring context
  (scenario scope) alongside the steps.

## Quick Start

Register the steps through the Cucumber glue package (no manual wiring) and bootstrap the Spring context:

```java
import guru.nicks.commons.cucumber.world.BpmnCommonWorld;

import io.cucumber.spring.CucumberContextConfiguration;
import org.springframework.test.context.ContextConfiguration;

@CucumberContextConfiguration
@ContextConfiguration(classes = BpmnCommonWorld.class)
public class CucumberBootstrap {
}
```

Then drive the process from a `.feature` file:

```gherkin
Background:
  Given load process definition "ValidateForm" from file "bpmn/ValidateForm.bpmn"

Scenario: Process state right after start
  Given process business key is "orderId:1"
  When start process
  Then process does not end
  And process awaits at activity "InputFormMessageWaitEvent"
  And process variable "orderId" is null
```

## Examples

### Deploy and start a process

`loadProcessDefinitionFromFile(processDefinitionKey, filename)` deploys the BPMN resource from the classpath
(`bpmn/TestProcess.bpmn` means `src/main/resources/bpmn/TestProcess.bpmn`) and remembers both the definition key and
the filename in the world. `startProcessWithVariables:` takes a Cucumber data table rendered into a
`Map<String, Object>`.

```gherkin
Given load process definition "OrderProcess" from file "bpmn/OrderProcess.bpmn"
And process business key is "orderId:42"
When start process with variables:
  | orderId | 42 |
```

The corresponding Java signatures:

```java
void loadProcessDefinitionFromFile(String processDefinitionKey, String filename)
void setProcessBusinessKey(String processBusinessKey)
void startProcess()
void startProcessWithVariables(Map<String, Object> variables)
```

### Correlate a message

Sends the message to the process instance captured by `startProcess()` / `startProcessWithVariables(...)` (via
`BpmnCommonWorld.getProcess().getId()`).

```gherkin
When send process message "InputFormMessage"
```

```java
void sendMessageToProcess(String messageName)
```

### Advance through async boundaries

With async job execution disabled, `process awaits at activity <id>` first asserts the wait state, then 'kicks' every
job the engine has queued — timers and async-before service tasks run their delegates on the spot. Occasional
`OptimisticLockingException`s from concurrent message/history updates are logged and skipped.

```gherkin
# pause occurs because this step has async-before and, with jobs disabled, manual advancement is required
Then process awaits at activity "ServiceTask_ValidateForm"
```

```java
void processWaitsAt(String activityId)
```

### Complete a user task

`user fills in form:` queries user tasks by business key and completes the last one with the table values.

```gherkin
When user fills in form:
  | orderTotal | 1.23 |
```

```java
void userEntersValue(Map<String, Object> variables)
```

### Assert end state, variables, and visited activities

```gherkin
Then process variable "isFormValid" is "true"
And process variable "orderId" is null
And process ends
And process visited activities:
  | Gateway_IsFormValid           |
  | MainSubprocessEnd_FormIsValid |
  | ProcessEnd                    |
```

```java
void processVariableEquals(String name, String value)
void processVariableEqualsNull(String name)
void processNotEnded()
void processEnded()
void processPassed(List<String> activityIds)
```

## Notes

- **Job execution must be off:** the `process awaits at activity` step assumes
  `camunda.bpm.job-execution.enabled=false` in test properties — otherwise async jobs advance the process on their
  own, and the manual 'kick' executes them twice (which is harmless for idempotent delegates but changes timing).
- **MySQL warning:** Camunda officially reports DB deadlocks when the isolation level is `REPEATABLE READ` (the
  MySQL default; PostgreSQL uses `READ_COMMITTED`). To run Camunda with MySQL, set the isolation level to
  `READ COMMITTED` manually, which may interfere with business logic.
- **`user fills in form:` is order-sensitive:** it submits the *last* task returned by `TaskService.createTaskQuery()`
  filtered by the business key.
- **Variable comparison is string-based:** `process variable ... is ...` converts the stored value with
  `asString()` and compares exactly; use the `is null` step for absent values.
- All steps are also available in Russian (`@Дано` / `@Если` / `@То` annotations, e.g.
  `загрузить определение процесса {string} из файла {string}`), so the same class serves both feature languages.

## See Also

- [BpmnCommonWorld](world/BpmnCommonWorld.md) — the scenario-scoped state these steps read and write
- [Module README](../../../../../README.md)
- Cucumber tests: [ValidateFormProcess.feature](../../../../../src/test/resources/cucumber/ValidateFormProcess.feature),
  [ValidateFormProcessRu.feature](../../../../../src/test/resources/cucumber/ValidateFormProcessRu.feature)
