# BpmnCommonWorld

`guru.nicks.commons.cucumber.world.BpmnCommonWorld` — module `camunda-test-starter`.

Scenario-scoped Spring bean holding the BPMN test state that [BpmnCommonSteps](../BpmnCommonSteps.md) and your own
step classes share: the deployed process definition (file + key), the business key, and the running
`ProcessInstance`. Thanks to `@ScenarioScope`, every Cucumber scenario gets a fresh copy, so scenarios never leak
state into each other.

## Overview

- `@Component` + `@ScenarioScope` (`io.cucumber.spring.ScenarioScope`): one instance per scenario, not per context.
- Lombok `@Data`: getters and setters for all four fields (`getProcess()`, `setProcess(...)`, etc.).
- Domain-specific, not feature-specific: put any process-related state here that multiple step classes need.
- Populated by `BpmnCommonSteps` — `loadProcessDefinitionFromFile(...)` fills the definition fields,
  `startProcess()` sets `process`, and so on.

## Quick Start

Register it on the Cucumber Spring context (scenario scope is honored by `io.cucumber.spring`):

```java
import guru.nicks.commons.cucumber.world.BpmnCommonWorld;

import io.cucumber.spring.CucumberContextConfiguration;
import org.springframework.test.context.ContextConfiguration;

@CucumberContextConfiguration
@ContextConfiguration(classes = BpmnCommonWorld.class)
public class CucumberBootstrap {
}
```

Inject it into your own step class to read or extend the shared state:

```java
import guru.nicks.commons.cucumber.world.BpmnCommonWorld;

import io.cucumber.java.en.Then;
import lombok.RequiredArgsConstructor;

import static org.assertj.core.api.Assertions.assertThat;

@RequiredArgsConstructor
public class MyProcessSteps {

    // DI
    private final BpmnCommonWorld bpmnCommonWorld;

    @Then("process definition key is {string}")
    public void processDefinitionKeyIs(String processDefinitionKey) {
        assertThat(bpmnCommonWorld.getProcessDefinitionKey()).isEqualTo(processDefinitionKey);
    }

}
```

## Examples

### Fields

| Field | Type | Set by |
|---|---|---|
| `processDefinitionFile` | `String` | `loadProcessDefinitionFromFile(...)` — classpath filename, e.g. `bpmn/OrderProcess.bpmn` |
| `processDefinitionKey` | `String` | `loadProcessDefinitionFromFile(...)` — first step argument |
| `processBusinessKey` | `String` | `setProcessBusinessKey(...)` |
| `process` | `org.camunda.bpm.engine.runtime.ProcessInstance` | `startProcess()` / `startProcessWithVariables(...)` |

All fields come with Lombok-generated accessors, so this works too:

```java
bpmnCommonWorld.setProcessBusinessKey("orderId:42");
String businessKey = bpmnCommonWorld.getProcessBusinessKey();
```

## Notes

- **Scenario scope:** the bean is recreated for every scenario — never use it to pass data between scenarios.
- **`getProcess()` may return `null`** before a start step has run; steps that need the instance would fail at the
  Camunda assertion stage, not here.
- The class is deliberately generic (no feature-specific fields) — add your own scenario-scoped worlds for
  feature-specific state instead of extending this one.

## See Also

- [BpmnCommonSteps](../BpmnCommonSteps.md) — the step definitions that populate this world
- [Module README](../../../../../../README.md)
