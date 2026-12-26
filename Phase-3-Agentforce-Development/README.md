# Phase 3: Agentforce Development & UI/UX Customization

## Overview

This phase focuses on developing and configuring the AI-powered customer support system for the SwiftShip Tracker project using Salesforce Agentforce.

An AI agent named **SwiftShip Track** was configured to handle customer queries related to parcel tracking and delivery information. The Agentforce architecture uses specialized subagents to categorize and manage different types of customer requests.

Salesforce Flow integration was also configured through a custom Agentforce action to retrieve parcel details from Salesforce records.

## Objectives

- Create and configure the SwiftShip Track AI agent.
- Configure the Agent Router for handling customer requests.
- Develop specialized subagents for different query categories.
- Create custom actions for parcel information retrieval.
- Integrate Salesforce Flow with Agentforce.
- Configure agent instructions, action inputs and outputs.

## Implementation Details

### 1. Agent Configuration

Created and configured the **SwiftShip Track** agent using Salesforce Agentforce.

The agent is designed to assist customers with parcel-related queries and provide relevant information through conversational interactions.

**Screenshot:**

![Agent Configuration](01-Agent-Configuration.png)

### 2. Agent Architecture and Subagents

Configured specialized subagents to handle different categories of customer requests.

The configured subagents include:

- **Parcel Updates:** Handles parcel tracking and shipment-related queries.
- **Ambiguous Question:** Handles unclear or incomplete customer requests.
- **Escalation:** Handles queries requiring additional assistance.
- **Off Topic:** Handles requests unrelated to parcel tracking.

The Agent Router directs incoming customer messages to the appropriate subagent.

**Screenshot:**

![Agent Architecture](02-Agent-Architecture.png)

### 3. Custom Action Creation

Created a custom Agentforce action named **Get Parcel Details** to connect the AI agent with Salesforce Flow.

This action is intended to retrieve parcel information from Salesforce based on the provided input.

**Screenshot:**

![Custom Action Creation](03-Action-Creation.png)

### 4. Action Configuration

Configured the action using the existing **Parcel Details** Salesforce Flow.

The action configuration includes:
- Reference Action Type: Flow
- Reference Action: Parcel Details
- Action description and output configuration
- Loading text for action execution

**Screenshot:**

![Action Configuration](04-Action-Configuration.png)

### 5. Input and Output Configuration

Configured the Flow variables required for passing parcel identification information and returning parcel details.

The input configuration uses the TrackingNumber variable, while the output configuration is intended to provide the retrieved parcel information to Agentforce.

**Screenshot:**

![Input and Output Configuration](05-Input-Output-Configuration.png)

## Agentforce Workflow

1. A customer submits a parcel-related query.
2. The Agent Router identifies the appropriate query category.
3. The Parcel Updates subagent handles parcel tracking requests.
4. The Get Parcel Details action invokes the connected Salesforce Flow.
5. The Flow retrieves the matching parcel record using the configured input.
6. The retrieved information is intended to be used by the AI agent to respond to the customer.

## Outcome

- Configured the SwiftShip Track AI agent.
- Established a subagent-based architecture.
- Created the Get Parcel Details custom action.
- Configured the connection with the Parcel Details Salesforce Flow.
- Prepared the agent for parcel-related conversational interactions.

## Next Phase

**Phase 4: Data Migration, Testing & Security**

The next phase focuses on validating Salesforce records, testing Flow execution, evaluating Agentforce responses, and troubleshooting integration issues.
