# SwiftShip Tracker – AI-Powered Parcel Tracking & Customer Support

## Project Overview

SwiftShip Tracker is an AI-powered parcel tracking and customer support solution developed using Salesforce and Agentforce. The project aims to simplify parcel management by providing a centralized system for storing parcel information, retrieving shipment details, and assisting customers through an AI-powered conversational agent.

The solution combines Salesforce custom objects, automation flows, and Agentforce AI agents to support parcel-related queries and improve customer service operations.

## Problem Statement

Traditional parcel tracking and customer support processes often involve manual record searches and repetitive customer inquiries. This can lead to delays in retrieving shipment information and increased support workload.

SwiftShip Tracker addresses these challenges by integrating Salesforce data management and workflow automation with Agentforce to provide an intelligent customer support experience.

## Project Objectives

- Develop a centralized parcel management system using Salesforce.
- Create custom objects and fields to maintain parcel information.
- Automate parcel record retrieval using Salesforce Flows.
- Integrate Agentforce AI agents for handling parcel-related queries.
- Enable customers to request parcel details using a Parcel ID.
- Improve customer support through automated information retrieval.

## Technology Stack

| Technology | Purpose |
|---|---|
| Salesforce CRM | Data management and backend |
| Salesforce Custom Objects | Parcel information storage |
| Salesforce Flow Builder | Workflow automation |
| Agentforce | AI-powered customer assistance |
| Agentforce Subagents | Handling specific customer queries |
| GitHub | Version control and project documentation |

## Project Implementation

The project is organized into five development phases.

### Phase 1: Requirement Analysis & Planning

**Progress: 90%**

This phase focuses on understanding project requirements, identifying the system objectives, and planning the overall implementation.

Key activities:
- Requirement gathering and analysis.
- Identification of parcel management requirements.
- Defining system functionality and objectives.
- Planning the Salesforce and Agentforce integration.

**Documentation:** Refer to the `Phase-1-Requirements/` folder.

### Phase 2: Salesforce Development – Backend & Configurations

**Progress: 90%**

This phase focuses on creating the Salesforce data structure and implementing backend automation.

Key activities:
- Created custom Salesforce objects for parcel management.
- Configured parcel-related fields and relationships.
- Implemented parcel identification using Parcel ID.
- Developed Salesforce Flow to retrieve parcel records.
- Configured record retrieval using Parcel ID as the search condition.

**Implementation Screenshots**

**1. Salesforce Object Configuration**

![Shipment Object]"C:\Users\Khushi\Desktop\Project_Screenshots\01-Shipment-Object-setup.png")

**2. Parcel Custom Object**

![Parcel Custom Object](Phase-2-Salesforce-Development/02-Parcel-Custom-Object.png)

**3. Parcel Fields and Relationships**

![Parcel Fields](Phase-2-Salesforce-Development/03-Parcel-Fields-Relationships.png)

**4. Parcel Details Flow**

![Parcel Details Flow](Phase-2-Salesforce-Development/04-Parcel-Details-Flow.png)

### Phase 3: Agentforce Development & UI/UX Customization

**Progress: 90%**

This phase focuses on configuring the Agentforce AI agent and integrating Salesforce automation with conversational customer support.

Key activities:
- Created the SwiftShip Track AI agent.
- Configured the Agent Router for handling customer requests.
- Developed the Parcel Updates subagent.
- Configured the Get Parcel Details action.
- Connected the Salesforce Flow with the Agentforce action.
- Configured input and output variables for parcel information retrieval.

**Implementation Screenshots**

**1. Agent Configuration**

![Agent Configuration](Phase-3-Agentforce-Development/01-Agent-Configuration.png)

**2. Agent Action Creation**

![Agent Action](Phase-3-Agentforce-Development/02-Agent-Action-Creation.png)

**3. Action Output Configuration**

![Action Output](Phase-3-Agentforce-Development/03-Action-Output-Configuration.png)

**4. Parcel ID Input Configuration**

![Parcel Input](Phase-3-Agentforce-Development/04-Parcel-ID-Input.png)

**5. Agentforce Overview**

![Agentforce Overview](Phase-3-Agentforce-Development/05-Agentforce-Overview.png)

### Phase 4: Data Migration, Testing & Security

**Progress: 90%**

This phase focuses on validating parcel records, testing Salesforce Flows, and evaluating Agentforce interactions.

Key activities:
- Created sample parcel records in Salesforce.
- Tested parcel record retrieval through Flow Builder.
- Performed Flow debugging and execution checks.
- Tested Agentforce parcel tracking interactions.
- Reviewed action execution and troubleshooting scenarios.

**Implementation Screenshots**

**1. Sample Parcel Record**

![Sample Parcel](Phase-4-Testing-and-Security/01-Sample-Parcel-Record.png)

**2. Flow Debug Output**

![Flow Debug](Phase-4-Testing-and-Security/02-Flow-Debug-Output.png)

**3. Flow Execution Testing**

![Flow Execution](Phase-4-Testing-and-Security/03-Flow-Execution.png)

**4. Agentforce Testing**

![Agent Testing](Phase-4-Testing-and-Security/04-Agent-Testing.png)

### Phase 5: Deployment, Documentation & Maintenance

**Progress: 90%**

This phase focuses on preparing the project for deployment, maintaining technical documentation, and identifying future improvements.

Key activities:
- Organizing project documentation.
- Maintaining implementation screenshots.
- Preparing GitHub repository documentation.
- Identifying future enhancements.
- Reviewing deployment and maintenance requirements.

## Key Features

- **Parcel Management:** Centralized storage of parcel information using Salesforce custom objects.
- **Parcel Identification:** Unique Parcel ID for identifying individual shipments.
- **Automated Record Retrieval:** Salesforce Flow retrieves parcel information based on the provided Parcel ID.
- **AI-Powered Customer Support:** Agentforce assists customers with parcel-related queries.
- **Subagent-Based Architecture:** Dedicated Parcel Updates subagent handles parcel tracking requests.
- **Workflow Automation:** Integration of Salesforce Flows with Agentforce actions.

## Challenges & Learning Outcomes

During development, the project provided practical experience in:

- Designing Salesforce custom objects and relationships.
- Configuring record retrieval and variable assignments in Flow Builder.
- Connecting Salesforce Flows with Agentforce actions.
- Configuring agent inputs, outputs, and subagent instructions.
- Debugging Flow execution and troubleshooting agent action errors.
- Understanding how AI agents interact with CRM data.

## Future Enhancements

- Real-time parcel location tracking through external logistics APIs.
- Automated email and SMS delivery notifications.
- Estimated delivery updates and shipment alerts.
- Customer-facing parcel tracking interface.
- Advanced analytics and parcel performance dashboards.
- Improved exception handling and escalation workflows.

## Project Repository

GitHub: https://github.com/Khushi-1005/SwiftShip-Tracker-Project

## Conclusion

SwiftShip Tracker demonstrates the integration of Salesforce CRM, workflow automation, and Agentforce AI capabilities to develop an intelligent parcel management and customer support solution.

The project provides hands-on experience in Salesforce development, business process automation, AI agent configuration, and CRM-based application development.
