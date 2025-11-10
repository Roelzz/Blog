---
title: Passing Variables from Parent to Connected Child Agents in Copilot Studio
description: How to share variables like ticket IDs and customer context between parent and connected child agents using the correct YAML configuration.
date: 2025-11-11
tags: [copilot-studio, multi-agent, connected-agents, variables, tutorial]
---

# Passing Variables from Parent to Connected Child Agents in Copilot Studio

## The Problem

You're building a multi-agent architecture in Copilot Studio. Your parent agent needs to pass specific data to a connected child agent. Maybe it's a ticket ID, a personnel number, or customer context that the child agent needs to do its job.

You set up the parent to pass the variable through `BeginDialog` options. You configure the wrapper. You declare `inputType` in the child. Everything looks right.

But the child agent gets nothing. The variable is empty.

This is one of the most common issues when working with connected agents in Copilot Studio. The problem isn't your logic. It's that the variable passing mechanism works differently than the documentation suggests.

## The Real-World Scenario

Let's say you're building a support agent system:

- **Parent agent** handles initial customer queries and determines which specialist to call
- **Child agent** (IT Support) handles technical issues but needs the ticket ID to look up details and take action

The parent identifies the ticket, but the child needs that same ticket ID to function. You need to pass it explicitly.

## The Solution: Use outputType in the Wrapper

The key is understanding that connected agent wrappers use `outputType` to define what variables can be passed TO the child agent. This seems backwards (you'd expect `inputType`), but it's how Copilot Studio's connected agent bridge works.

Here's the complete pattern that works.

### Step 1: Parent Agent Passes the Variable

In your parent agent's topic, use `BeginDialog` with `options` to send the variable:

```yaml
kind: AdaptiveDialog
modelDescription: Test topic for passing variables to child agent
beginDialog:
  kind: OnRecognizedIntent
  id: main
  intent:
    triggerQueries:
      - test stepchild
      - test variable passing
      - run variable test

  actions:
    - kind: SetVariable
      id: set_ticket
      variable: Topic.TicketID
      value: TICKET-12345

    - kind: SendActivity
      id: msg_before
      activity: "Parent: Passing ticket ID '{Topic.TicketID}' to IT Support agent..."

    - kind: BeginDialog
      id: call_child
      dialog: crf88_dataverseAnalytics.InvokeConnectedAgentTaskAction.ITSupportAgent
      options:
        TicketID: =Topic.TicketID

    - kind: SendActivity
      id: msg_after
      activity: "Parent: IT Support agent finished processing!"

inputType: {}
outputType: {}
```

**Key points:**
- Set your variable in the parent (here using `Topic.TicketID`)
- Pass it through `options` in the `BeginDialog` call
- The property name (`TicketID`) must match what the wrapper expects

### Step 2: Connected Agent Wrapper Configuration

This is where the magic happens. The wrapper needs `outputType` (not `inputs`) to bridge the variable to the child:

```yaml
kind: TaskDialog
modelDisplayName: IT Support Agent
modelDescription: Handles technical support issues and ticket management
action:
  kind: InvokeConnectedAgentTaskAction
  outputType:
    properties:
      TicketID:
        displayName: TicketID
        description: The ticket ID for this support request
        type: String

  botSchemaName: crf88_itSupportAgent
  historyType:
    kind: ConversationHistory
```

**Critical detail:** The `outputType` property name (`TicketID`) must match what the parent sends in `options`.

This configuration acts as the bridge. When the parent calls with `options: TicketID: =Topic.TicketID`, the wrapper's `outputType` makes that variable available to the child agent.

### Step 3: Child Agent Receives the Variable

The child agent declares what it expects in `inputType` and accesses it as a Topic variable:

```yaml
kind: AdaptiveDialog
modelDescription: IT Support agent that needs ticket context
beginDialog:
  kind: OnRecognizedIntent
  id: main
  intent: {}
  actions:
    - kind: SendActivity
      id: greeting
      activity: "IT Support: Processing your request"

    - kind: SendActivity
      id: show_ticket
      activity: "IT Support: Working on ticket {Topic.TicketID}"

inputType:
  properties:
    TicketID:
      type: String
      title: Ticket ID

outputType: {}
```

**Key points:**
- Declare the variable in `inputType` with the same name (`TicketID`)
- Access it as `{Topic.TicketID}` in your messages and logic
- The variable scope is `Topic`, not `Global`

## Why This Works

The architecture has three layers:

1. **Parent** sends data via `BeginDialog` options
2. **Wrapper** acts as a bridge, using `outputType` to declare what variables are available
3. **Child** receives data through `inputType` and accesses it as Topic variables

Think of the wrapper's `outputType` as declaring the contract: "These are the variables that can flow from parent to child." When the parent calls with matching option names, the wrapper makes them available to the child's `inputType`.

## Common Mistakes to Avoid

**Name mismatches:** The variable name must be identical at each layer:
- Parent: `options: TicketID`
- Wrapper: `outputType: properties: TicketID`
- Child: `inputType: properties: TicketID`

**Using `inputs` instead of `outputType`:** Earlier documentation suggested using an `inputs` section in the wrapper. That doesn't work for variable passing. Use `outputType`.

**Wrong variable scope:** The child receives these as `Topic` variables, not `Global` variables. Use `{Topic.TicketID}`, not `{Global.TicketID}`.

**Forgetting `inputType`:** If the child doesn't declare the variable in `inputType`, it won't receive anything, even if the parent and wrapper are configured correctly.

## Testing Your Implementation

After setting up all three pieces, test the flow:

1. Trigger the parent agent
2. Parent should show it's sending the variable
3. Child agent should display the received value
4. Parent should confirm completion

If the child shows an empty variable, check:
- Variable names match exactly at all three layers
- Wrapper has `outputType` (not `inputs`)
- Child declares it in `inputType`
- You're referencing `Topic.VariableName` in the child

## Passing Multiple Variables

You can pass multiple variables using the same pattern. Just add more properties:

**Parent:**
```yaml
options:
  TicketID: =Topic.TicketID
  CustomerID: =Topic.CustomerID
  Priority: =Topic.Priority
```

**Wrapper:**
```yaml
outputType:
  properties:
    TicketID:
      displayName: TicketID
      description: The ticket ID
      type: String
    CustomerID:
      displayName: CustomerID
      description: The customer ID
      type: String
    Priority:
      displayName: Priority
      description: Ticket priority level
      type: String
```

**Child:**
```yaml
inputType:
  properties:
    TicketID:
      type: String
      title: Ticket ID
    CustomerID:
      type: String
      title: Customer ID
    Priority:
      type: String
      title: Priority
```

## Use Cases for Variable Passing

This pattern is essential for:

**Context preservation:** Passing customer data, session info, or conversation state between agents

**Entity sharing:** Sharing IDs (ticket, customer, order) so child agents can look up or act on specific records

**Workflow coordination:** Passing status flags or step indicators in multi-agent workflows

**Authentication context:** Sharing user identity or permissions between parent and specialized child agents

## Additional Resources

For more information on connected agents in Copilot Studio:
- [Microsoft Docs: Add other agents (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-add-other-agents)
- [Microsoft Docs: Work with variables](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-variables)
- [Microsoft Docs: Manage topic inputs and outputs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-managing-topic-inputs-outputs)

## Wrapping Up

Variable passing between parent and connected child agents isn't obvious from the documentation. The key insight is that the wrapper's `outputType` defines what variables can flow from parent to child, bridging the `BeginDialog` options to the child's `inputType`.

Once you understand this pattern, you can build sophisticated multi-agent architectures where specialized agents collaborate while sharing the context they need to do their jobs.

Got questions about connected agents or multi-agent orchestration? Drop a comment or reach out to the Copilot Studio CAT team.
