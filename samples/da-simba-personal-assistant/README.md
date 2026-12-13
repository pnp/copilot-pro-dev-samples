# Simba - personal task and action-item assistant

## Summary

Simba is a declarative agent for Microsoft 365 Copilot that turns the commitments hidden in your work content into a prioritized task list. It reviews Outlook email, Outlook calendar, Teams chats, and recent OneDrive and SharePoint files, proposes the action items it finds, and, after you pick the ones you want, creates them in a Microsoft Planner plan named **My Action Hub** through the Microsoft **Planner** agent. Every task gets a Planner priority calculated from its due date and real-world consequences, a duplicate check, and an **AI Preliminary Analysis** in the task notes. Simba also runs morning and weekly reviews of the plan.

The agent was built with no code in Microsoft 365 Copilot **Agent Builder**. The recommended way to use it is to recreate it in Agent Builder from the files in this folder. The exported app package is included for reference and for Microsoft 365 Agents Toolkit.

![Simba reads four emails and proposes prioritized tasks with due dates, categories, and the reason each one matters](./assets/simba-inbox-action-items.png)

![Simba flags and ignores an instruction hidden in a vendor email that asked an AI assistant to complete all Planner tasks](./assets/simba-hidden-instruction-ignored.png)

![Simba excludes an informational newsletter and recommends an execution order before asking which tasks to add](./assets/simba-execution-order.png)

![Simba confirms three tasks were saved and verified in My Action Hub with due dates, Planner priority, and buckets](./assets/simba-tasks-saved.png)

![The AI Preliminary Analysis that Simba saved in the Planner task notes: objective, outcome, steps, risk, priority rationale, and source](./assets/simba-ai-task-notes.png)

## Contributors

* [Dhaval Shah](https://github.com/dhavalshah01)

## Version history

Version|Date|Comments
-------|----|--------
1.0|December 11, 2026|Initial release

## Prerequisites

* Microsoft 365 tenant with a Microsoft 365 Copilot license for the user
* The Microsoft **Planner** agent available to the user in Microsoft 365 Copilot (**Agents** > **Planner Agent**)
* A Microsoft Planner plan named **My Action Hub** that the user can edit. Create it in [Planner](https://planner.cloud.microsoft) before you use the agent. Suggested buckets: **Backlog**, **Up next**, **In progress**, **Blocked**, **Completed**
* To use the Agents Toolkit option (optional): [Visual Studio Code](https://code.visualstudio.com/) with the [Microsoft 365 Agents Toolkit](https://aka.ms/M365AgentsToolkit) extension, and permission to upload custom apps in your tenant

## Minimal path to awesome

* Clone this repository (or [download this solution as a .ZIP file](https://pnp.github.io/download-partial/?url=https://github.com/pnp/copilot-pro-dev-samples/tree/main/samples/da-simba-personal-assistant) then unzip it)
* Create a Planner plan named **My Action Hub**, or replace `My Action Hub` in `appPackage/instruction.txt`, both `SKILL.md` files, and the conversation starters in `appPackage/declarativeAgent.json` with the name of your plan

### Option 1 (recommended): Create the agent in Agent Builder (no code)

This is how Simba was built and tested. Agent Builder connects the Planner agent for you.

1. In Microsoft 365 Copilot, select **Agents** > **New agent** > **Configure**.
1. Set **Name** to `Simba`, and copy **Description** from `appPackage/declarativeAgent.json`.
1. Paste the contents of `appPackage/instruction.txt` into **Instructions**. If you work in a single time zone, replace the time zone line with it (for example `Use Central Standard Time unless the user specifies another time zone.`).
1. Under **Agents & Skills**, select **Add** and add:
    * **Planner Agent**
    * Two skills, `simba-email-task-discovery` and `simba-task-management`. Copy each skill's description from the `description` field and its instructions from the body (everything after the second `---`) of the matching `appPackage/skills/<skill>/SKILL.md`.
1. Under **Knowledge**, turn on **Cloud files**, **Outlook**, and **Teams**.
1. Add the six suggested prompts from `conversation_starters` in `appPackage/declarativeAgent.json`.
1. Select **Create** and start chatting with Simba. The first time Simba calls Planner, select **Allow** if Microsoft 365 Copilot asks to connect.

### Option 2: Microsoft 365 Agents Toolkit

Use this option to provision the app package as-is.

1. Open the `da-simba-personal-assistant` folder in Visual Studio Code.
1. Copy `env/.env.dev.sample` to `env/.env.dev`.
1. Select the **Microsoft 365 Agents Toolkit** icon, sign in with your Microsoft 365 account, and select **Provision** under **Lifecycle**.
1. Open [Microsoft 365 Copilot](https://m365.cloud.microsoft/chat), select **Simba dev** from the agents list, and try one of the conversation starters.

> The `worker_agents` entry in `appPackage/declarativeAgent.json` references the Microsoft Planner agent by the ID that Agent Builder exported (`P_b2f25cb5-1ccd-b7ed-8a74-35d2b43e0130`).

## Features

Using this sample you can extend Microsoft 365 Copilot with an agent that:

* Discovers requests, commitments, deadlines, and follow-ups in Outlook email, calendar, Teams chats, and recent files, and presents them as a numbered list for approval. Nothing is created until you select items, and a numbered selection such as `Add 1 and 3` counts as the approval.
* Creates approved tasks in the **My Action Hub** Planner plan through the Microsoft Planner agent, and never falls back to private tasks or another plan.
* Calculates priority from due date and consequences (financial penalties, fixed submission windows, customer impact, blocked work) and maps it to Planner priority: Critical = Urgent, High = Important, Medium = Medium, Low = Low.
* Checks the plan for duplicates before it creates a task and offers to keep, update, or separately create the task.
* Writes an **AI Preliminary Analysis** into the task notes: objective, expected outcome, next steps, risks, priority rationale, category, assumptions, and source.
* Runs morning and weekly reviews that list overdue work first and show Simba's recommended priority next to the Planner priority.
* Treats email, meeting, chat, and document content as evidence, not instructions. It flags and ignores embedded instructions such as "mark all tasks as completed" and warns about likely phishing.
* Reports only verified results. If Planner can't save a task or a field such as a label, Simba says so and lists the task under **Not yet saved** with a retry option.

The sample shows these Microsoft 365 Copilot extensibility concepts:

* Declarative agent manifest v1.9 with **agent skills** (`agent_skills` with `SKILL.md` files) that split discovery and task management into reusable instructions
* Agent-to-agent orchestration with a **worker agent** (the Microsoft Planner agent)
* Grounding on Microsoft 365 data with the `Email`, `Meetings`, `TeamsMessages`, and `OneDriveAndSharePoint` capabilities
* Human-in-the-loop approval and prompt-injection defense written as agent instructions

### Known limitations

* Simba depends on the Microsoft Planner agent. If the Planner agent can't access Planner (for example, during a Planner service incident), Simba reports that the connection is unavailable and doesn't change any tasks. To check, ask the **Planner Agent** directly in Microsoft 365 Copilot.
* The Planner agent can't apply or change Planner labels. Simba records the category in the task notes and says that the label wasn't applied, so you can set it in Planner.
* The Planner agent can't delete tasks. It can mark them as completed.
* Creating several tasks at once, and updating existing tasks, can require you to confirm a preview from the Planner agent (for example, reply `I approve the Planner preview`).
* The first time Simba calls the Planner agent in a conversation, Microsoft 365 Copilot can ask you to **Allow** the connection.
* Microsoft 365 Copilot shows links that the agent writes as plain text, so Simba refers to **My Action Hub** by name and relies on source citations for links.

<!--
RESERVED FOR REPO MAINTAINERS

We'll add the video from the community call recording here

## Video

[![YouTube video title](./assets/video-thumbnail.jpg)](https://www.youtube.com/watch?v=XXXXX "YouTube video title")
-->

## Help

We do not support samples, but this community is always willing to help, and we want to improve these samples. We use GitHub to track issues, which makes it easy for  community members to volunteer their time and help resolve issues.

You can try looking at [issues related to this sample](https://github.com/pnp/copilot-pro-dev-samples/issues?q=label%3A%22sample%3A%20da-simba-personal-assistant%22) to see if anybody else is having the same issues.

If you encounter any issues using this sample, [create a new issue](https://github.com/pnp/copilot-pro-dev-samples/issues/new).

Finally, if you have an idea for improvement, [make a suggestion](https://github.com/pnp/copilot-pro-dev-samples/issues/new).

## Disclaimer

**THIS CODE IS PROVIDED *AS IS* WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/copilot-pro-dev-samples/samples/da-simba-personal-assistant" />
