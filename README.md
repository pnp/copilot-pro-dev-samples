# Microsoft 365 Copilot pro-developer samples

[![Copilot Pro Dev Samples gallery showing community samples, search, and agent type filters](./assets/sample-gallery.png)](https://pnp.github.io/copilot-pro-dev-samples/)

**[Explore the Copilot Pro Dev Samples gallery](https://pnp.github.io/copilot-pro-dev-samples/)**

Community-built agents, plugins, and extensibility patterns for [Microsoft 365 Copilot](https://learn.microsoft.com/microsoft-365-copilot/extensibility/). Discover real-world scenarios, inspect the source, and adapt a sample to your own project.

- **[Browse samples](https://pnp.github.io/copilot-pro-dev-samples/)** by scenario or agent type.
- **[Get started](https://pnp.github.io/copilot-pro-dev-samples/getting-started/)** with prerequisites, setup guidance, and learning resources.
- **[Meet the contributors](https://pnp.github.io/copilot-pro-dev-samples/contributors/)** and see **[what's new](https://pnp.github.io/copilot-pro-dev-samples/whats-new/)**.
- **[Contribute a sample](https://pnp.github.io/copilot-pro-dev-samples/contributing/)** and share what you have learned.

> [!NOTE]
> Maintained with the [Microsoft 365 & Power Platform Community](https://aka.ms/community/home). Samples are provided *as is*, not as officially supported products. See [SUPPORT.md](./SUPPORT.md).

> **Sharing is caring!** Join our [community calls](https://aka.ms/community/calls), [demo what you have built](https://aka.ms/community/request/demo), or help someone else take their first step.

## Using the samples

Clone the repository, then work within the sample you want to run:

```sh
git clone https://github.com/pnp/copilot-pro-dev-samples.git
cd copilot-pro-dev-samples
cd samples
cd <sample-folder>
```

Follow that sample's README for its exact toolchain, licensing, tenant, permission, configuration, and deployment requirements. There is no single build command for all samples. You can also use **Download sample** in the gallery to download an individual sample folder.

## Repository structure

| Path | Purpose |
| --- | --- |
| [`samples/`](./samples) | Self-contained sample source, README, metadata, and screenshots |
| [`templates/`](./templates) | Submission templates for declarative agents, plugins, custom engine agents, and Copilot Studio |
| [`assets/`](./assets) | Repository-level gallery screenshot used in this README |
| [`site/`](./site) | Astro gallery, community pages, shared design assets, and site tests |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Sample naming, required files, metadata, and pull request guidance |

To work on the gallery, see the [site development guide](./site/README.md). Sample metadata in `samples/*/assets/sample.json` powers the gallery and contributor directory.

## Sample index

<details>
<summary>List of all the samples</summary>

<!-- begin_sample_list -->
| Title | Description | Author |
|-------|-------------|--------|
| [Adaptive Card Dialog (C#)](./samples/da-adaptive-card-dialog-csharp) | A declarative agent demonstrating how to open dialog boxes from Adaptive Cards in Microsoft 365 Copilot, built with C# and .NET 10 | Yugal Pradhan |
| [Adaptive Card Dialog (JS)](./samples/da-adaptive-card-dialog-js) | A declarative agent demonstrating how to open dialog boxes from Adaptive Cards in Microsoft 365 Copilot | Yugal Pradhan |
| [Adaptive Card Dialog (Python)](./samples/da-adaptive-card-dialog-python) | A declarative agent demonstrating how to open YouTube videos and interactive HTML quizzes in dialog boxes from Adaptive Cards in Microsoft 365 Copilot | Yugal Pradhan |
| [Adaptive Card Inline Edit (C#)](./samples/da-adaptive-card-inline-edit-csharp) | A declarative agent demonstrating inline editing of Adaptive Card responses in Microsoft 365 Copilot | Yugal Pradhan |
| [Adaptive Card Inline Edit (JS)](./samples/da-adaptive-card-inline-edit-js) | A declarative agent demonstrating inline editing of Adaptive Card responses in Microsoft 365 Copilot | Harikrishnan |
| [Adaptive Card Inline Edit (Python)](./samples/da-adaptive-card-inline-edit-python) | A declarative agent demonstrating inline editing of Adaptive Card responses in Microsoft 365 Copilot | Harikrishnan, Yugal Pradhan |
| [Agent PostPilot](./samples/da-PostPilotAgent) | Agent helps write LinkedIn post to announce Prompt of the week | Rabia Williams |
| [Azure Open AI Agent using TypeSpec for Microsoft 365 Copilot](./samples/da-typespec-azureopenai) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot using TypeSpec for Microsoft 365 Copilot that allows to connect to Azure Open AI API as an API plugin to send queries. | Reshmee |
| [Blog Post Helper Declarative Agent for Microsoft 365 Copilot Sample](./samples/da-BlogPostHelper) | Blog post helper declarative agent to help in the creation process. | Paul Bullock |
| [Blog Post Helper (Copilot Studio)](./samples/mcs-BlogPostHelper) | A Copilot Studio agent that assists in creating and managing blog posts. | Paul Bullock |
| [Finance Statement Agent (Copilot Studio)](./samples/mcs-finance-statement-agent) | A Copilot Studio agent that orchestrates an Azure-hosted pipeline to extract financial statements from PDF reports into downloadable Excel workbooks with multi-language support. | Shaji Sivaraman |
| [EduCoach – Academic Advising Agent (Copilot Studio)](./samples/mcs-EduCoach) | A Copilot Studio agent that helps university students with course search, prerequisite checks, enrollment requests, course recommendations, graduation audits, and waitlist notifications. | Lovy Jain |
| [Browse the menu and place an order at a local Italian restaurant using Microsoft 365 Copilot (C#)](./samples/da-ristorante-api-csharp) | A declarative agent that allows browsing a menu and placing orders at a local Italian restaurant using a C# Azure Function API plugin. | Yugal Pradhan |
| [Browse the menu and place an order at a local Italian restaurant using Microsoft 365 Copilot (JS)](./samples/da-ristorante-api-js) | A declarative agent that allows browsing a menu and placing orders at a local Italian restaurant using an Azure Function API. | Waldek Mastykarz |
| [Browse the menu and place an order at a local Italian restaurant using Microsoft 365 Copilot (Python)](./samples/da-ristorante-api-python) | A declarative agent that allows browsing and ordering at a restaurant using a Python Azure Function as the API backend. | Yugal Pradhan |
| [Browse the menu and place an order at a local Italian restaurant using Microsoft 365 Copilot and Dev Proxy](./samples/da-ristorante-api-devproxy) | A declarative agent for browsing and ordering at a restaurant that uses Dev Proxy to simulate the API without building a real backend. | Garry Trinder, Waldek Mastykarz |
| [Browse the menu and place an order at a local Italian restaurant using Microsoft 365 Copilot, Dev Proxy and API key authentication](./samples/da-ristorante-api-devproxy-apikey) | A declarative agent that demonstrates building a restaurant ordering experience with Dev Proxy simulating an API secured with API key authentication. | Garry Trinder, Waldek Mastykarz |
| [Browse the menu and place an order at a local Italian restaurant using Microsoft 365 Copilot, Dev Proxy and OAuth authentication](./samples/da-ristorante-api-devproxy-oauth) | A declarative agent using Dev Proxy to simulate a restaurant API secured with OAuth for authentication. | Garry Trinder, Waldek Mastykarz |
| [Call chat completions from Azure Open AI - No code!](./samples/da-azureopenai) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot that allows you to call Azure Open AI endpoint without any code. | Reshmee Auckloo |
| [Canvas Student](./samples/da-CanvasStudent) | Canvas Student is a learning assistant to help you interact with your Canvas LMS. This agent sample enables learners to interact with their courses using Microsoft 365 Copilot or Copilot Chat. Canvas Student empowers students to search through course content, generate ideas for learning, and improve the overall learning experience. | Juliano Menegazzo, Ayron Johnson |
| [Canvas Teacher](./samples/da-CanvasTeacher) | Canvas Teacher is a teaching assistant to help you interact with your Canvas LMS. This agent sample enables educators to interact with their courses using Microsoft 365 Copilot or Copilot Chat. Canvas Teacher empowers educators to plan their courses more effectively, giving them access to information in their courses, modules, assignments, pages, discussions, and announcements. | Juliano Menegazzo, Ayron Johnson |
| [Career Coach Declarative Agent for Microsoft 365 Copilot Sample](./samples/da-CareerCoach) | First Party Declarative Agent Career Coach shared as a sample | Marcus Castro |
| [CLI for M365 Helper](./samples/da-CLIForM365-helper) | This declarative helper helps users discover relevant CLI for Microsoft 365 commands from official documentation | Saurabh Tripathi |
| [Copilot Snow Wizard](./samples/da-snowwizard-js) | M365 Declarative Copilot that interfaces with ServiceNow to list and create incidents | Cristiano Goncalves, Luis Demetrio |
| [Declarative Agent - PnP Controls Assistant](./samples/da-pnpassistant) | This declarative agent is designed to assist users in finding more information about the PnP reusable React controls. | Guido Zambarda |
| [Declarative Agent The Simple Teacher for Microsoft 365 Copilot Sample](./samples/da-teacher) | The declarative agent The Simple Teacher acts as a friendly, patient, and humorous mentor for students aged 16 to 20, explaining technical concepts in simple, relatable language. | Peter Paul Kirschner |
| [Declarative Agent with an API plugin secured by Entra ID that validates its own tokens](./samples/da-repairs-oauth-validated-js) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot that answers questions about repairs. The agent uses an API plugin to connect to an API secured with OAuth. The project contains an Azure Function that validates tokens using an open source library. | Bob German, Waldek Mastykarz |
| [Declarative Agent with an API plugin secured by Entra ID that validates its own tokens (Python)](./samples/da-repairs-oauth-validated-python) | A declarative agent that demonstrates OAuth-secured API with token validation in Python using PyJWT instead of relying on Azure App Services Easy Auth. | YugalPradhan31 |
| [Declarative Agent with an API plugin that secured by Entra ID that validates its own tokens](./samples/da-XBoxGameMaster) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot that answers questions about repairs. The agent uses an API plugin to connect to an API secured with OAuth. The project contains an Azure Function that validates tokens using an open source library. | Bob German |
| [Declarative for Microsoft 365 Copilot with an API plugin connected to an API secured with OAuth](./samples/da-repairs-oauth-js) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot that answers questions about repairs. The agent uses an API plugin to connect to an API secured with OAuth. The project contains an Azure Function that serves as the API and uses the built-in Azure App Service authentication and authorization capabilities (also referred to as Easy Auth) to secure access to APIs. | Waldek Mastykarz |
| [Declarative for Microsoft 365 Copilot with an API plugin connected to a Python API secured with OAuth](./samples/da-repairs-oauth-python) | A declarative agent that answers questions about repairs using an API plugin connected to a Python Azure Function API secured with OAuth. | AjayJ12-MSFT |
| [Document Finder Declarative Agent for Microsoft 365 Copilot Sample](./samples/da-DocFinder) | First Party Declarative Agent Document Finder shared as a sample | Jeremy Thake |
| [Dynamics 365 Advisor](./samples/da-dynamics365-advisor) | A declarative agent that provides expert guidance on Dynamics 365 CRM, Power Platform, automation workflows, and Copilot Studio solutions. | Muhammad Shahzad Shafique |
| [ESA, The Environment Sustainability Agent using Microsoft 365 Copilot](./samples/da-environmentSustainability) | This sample showcases how to build a declarative agent for Microsoft 365 Copilot connected to a SharePoint site as knowledge base, named ESA, the Environment Sustainability Agent. ESA is an intelligent assistant developed to assist organizations in monitoring and optimizing their environmental impact. | Rabia Williams |
| [Executive Helper - Meeting preparation with executive bios](./samples/da-executive-helper) | A declarative agent that automates meeting preparation by generating comprehensive executive bios with career insights and rapport-building questions. | Microsoft 365 & Power Platform Community |
| [Foodbank Friend](./samples/da-foodbank-friend) | A declarative agent that helps users in the UK find local food banks, see what items they need, and schedule volunteer donation visits using the GiveFood API, Outlook Calendar, and SharePoint Lists. | Lee Ford |
| [Finding and apply for volunteer opportunities using Microsoft 365 Copilot with SharePoint List and Azure Ai Search - No code!](./samples/da-typespec-AzureAISearch_MsGraph-volunteeringapp) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot using TypeSpec that allows you to find and apply for volunteer opportunities using Microsoft 365 Copilot with SharePoint List and Azure Ai Search integration and authentication. | Reshmee Auckloo, Lee Ford |
| [Finding and apply for volunteer opportunities using Microsoft 365 Copilot with SharePoint List and Azure Ai Search - No code!](./samples/da-volunteeringapp) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot that allows you to find and apply for volunteer opportunities using Microsoft 365 Copilot with SharePoint List and Azure Ai Search integration and authentication. | Reshmee Auckloo, Lee Ford |
| [Geo Locator Game](./samples/da-geolocator-game) | This sample demonstrates how to create a Geo Locator Game declarative agent using Microsoft 365 Copilot. | Ayca Bas, Garry Trinder |
| [GitHub Issues Agent using TypeSpec for Microsoft 365 Copilot](./samples/da-typespec-github) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot using TypeSpec for Microsoft 365 Copilot that allows you ground responses in WebSearch, use CodeInterpreter and use the GitHub API as an API plugin to retrieve issues. | Sébastien Levert |
| [Graph QnA agent for Microsoft 365 Copilot](./samples/da-qna-graphapi-plugin) | Copilot declarative agent makes direct calls to Microsoft Graph | Franck Cornu |
| [HR Heldpdesk Declarative Agent](./samples/da-HRHelpdesk) | HR Helpdesk is a template Declarative Agent designed to help employees troubleshoot their issues using insights from ServiceNow KB, and if not successful create a case in the right Centre of Excellence/table without much burden on the end user. | Sébastien Levert, Akhil Sai Valluri, Garry Trinder |
| [Idea Coach Declarative Agent for Microsoft 365 Copilot Sample](./samples/da-IdeaCoach) | First Party Declarative Agent Idea Coach shared as a sample | Eric Scherlinger |
| [IT Helpdesk Declarative Agent](./samples/da-ITHelpdesk) | IT Helpdesk Agent is a Declarative Agent designed to assist employees with IT issues through (a) guided, conversational troubleshooting, (b) outage detection, and ticket creation for escalation – powered through ServiceNow offerings (Knowledge, Catalogue and Tickets).  | Sébastien Levert, Akhil Sai Valluri, Garry Trinder |
| [Learning Coach Declarative Agent for Microsoft 365 Copilot Sample](./samples/da-LearningCoach) | First Party Declarative Agent Learning Coach shared as a sample | Julie Chudakova |
| [Manage repairs using Microsoft 365 Copilot](./samples/da-typespec-repairs) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot using TypeSpec for Microsoft 365 Copilot that allows you to read, create, update and delete items from a Repairs system. The agent uses an API plugin to connect to an anonymous API. | Sébastien Levert |
| [Manage repairs using Microsoft 365 Copilot](./samples/da-typespec-repairs-apikey) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot using TypeSpec for Microsoft 365 Copilot that allows you to read, create, update and delete items from a Repairs system. The agent uses an API plugin to connect to an API-key protected API. | Sébastien Levert |
| [Manage repairs using Microsoft 365 Copilot using OAuth 2.0 authentication](./samples/da-typespec-repairs-oauth) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot using TypeSpec for Microsoft 365 Copilot that allows you to read, create, update and delete items from a Repairs system. The agent uses an API plugin to connect to an OAuth protected API. This sample is connecting to an already configured API. | Sébastien Levert |
| [Microsoft 365 Community Sample Agent](./samples/da-community-samples-agent) | Agent that connects to the Sample Solution Gallery APIs, using MCP to allow users to find samples within an agent. | Paul Bullock |
| [Microsoft Learn Search Agent](./samples/da-microsoftdocssearchagent) | An agent that helps users search and retrieve content from Microsoft Learn.  | Paul Bullock |
| [Monitor your Copilot declarative agents using TypeSpec and Application Insights](./samples/da-typespec-appinsights) | This sample demonstrates how to integrate Azure Application Insights into existing Copilot pro-code declarative agents using TypeSpec and API plugins. | Franck Cornu |
| [My Advanced Communication Buddy -  Declarative Agent with API Plugin for Microsoft 365 Copilot Sample](./samples/da-MyAdvancedCommsBuddy) | First Party Declarative Agent Career Coach shared as a sample | Paul Bullock |
| [My Communication Buddy](./samples/da-MyCommsBuddy) | Declarative Agent designed to assist user in creating corporate communications | Paul Bullock |
| [PM Spec Reviewer](./samples/da-PMSpecReviewer) | A Microsoft Teams app that helps Product Managers review product specifications using AI assistance. | Sid Mathur |
| [PM Spec Writer](./samples/da-PMSpecWriter) | A Microsoft Teams app that helps Product Managers write and manage product specifications using AI assistance. | Sid Mathur |
| [PnP PowerShell Assistant Agent](./samples/da-PnPPowerShell-assistant) | This declarative agent, named PnP PowerShell Assistant helps users creating PnP PowerShell cmdlets | Aimery Thomas |
| [PnP Script Samples Agent](./samples/da-PnPScriptSamplesAgent) | Agent for Copilot for Microsoft 365, is designed to assist users with PowerShell scripts related to PnP Script Samples. | Paul Bullock |
| [Positivity Agent](./samples/da-PositivityAgent) | An agent designed to premote positivity, motivation, and confidence-building support to users. | Paul Bullock |
| [Presentation Agent for Microsoft 365 Copilot](./samples/da-PresentationAgent) | Declarative agent helps users prepare for presentations | Jeremy Thake |
| [Product support declararative agent](./samples/da-product-support) | This sample demonstrates how to create a product support agent using Microsoft 365 Copilot. | Garry Trinder |
| [Prompt Coach Declarative Agent for Microsoft 365 Copilot Sample](./samples/da-PromptCoach) | First Party Declarative Agent Prompt Coach shared as a sample | Marcus Castro |
| [Resolve Mate ticketing system agent](./samples/da-resolvemate-api) | Demonstrates how to build a declarative agent for Microsoft 365 Copilot that allows you to manage customer support tickets efficiently. . | Ejaz Hussain |
| [Resource Allocation Assistant](./samples/da-resource-allocation) | Resource Allocation Assistant is a declarative AI Agent that helps managers optimize team workloads and balance resource allocation effectively. | Valeras Narbutas |
| [Rubber Duck Debugging Assistant](./samples/da-RubberDuck) | A declarative agent that acts as a virtual debugging companion using the rubber duck debugging method to help developers identify bugs through thoughtful questioning. | Guido Zambarda |
| [Retrieve and create my ToDo tasks - No code!](./samples/da-todo-tasks-graphapi-plugin) | This sample demonstrates how to retrieve and create my ToDo tasks. | Reshmee Auckloo |
| [Sales Genie Declarative Agent](./samples/da-SalesGenie) | Sales Genie is a Declarative Agent designed to help sales executives get instant, actionable insights from their Salesforce CRM, Microsoft 365, and the web — all via natural language. Whether you're preparing for an upcoming customer meeting, reviewing your opportunity pipeline, or logging call notes into Salesforce, Sales Genie acts as a smart assistant that streamlines your daily sales activities. It showcases complex workflows directly using instructions. | Sébastien Levert, Akhil Sai Valluri |
| [SharePoint Data Manager](./samples/da-sharepoint-data-manager) | A declarative agent that helps users manage and organize SharePoint and OneDrive content with document search, organization guidance, and access to official Microsoft documentation via MCP | Kateryna Turuntseva |
| [SharePoint Agents Finder declarative agent](./samples/da-sp-agents-finder) | SharePoint Agents Finder uses the Microsoft Graph API as a Copilot plugin in a declarative agent, leveraging the Microsoft Graph Search API /search/query endpoint to retrieve information about SharePoint Agents and event any file in Microsoft 365. | Mohammad Amer |
| [Simba - personal task and action-item assistant](./samples/da-simba-personal-assistant) | A declarative agent that turns commitments in email, meetings, Teams chats, and files into prioritized Microsoft Planner tasks through the Planner agent. | Dhaval Shah |
| [Tasks Agent using TypeSpec for Microsoft 365 Copilot that connects to the Microsoft Graph APIs](./samples/da-typespec-todo) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot using TypeSpec for Microsoft 365 Copilot that connects to the Tasks endpoints of the Microsoft Graph API through an API plugin. | Sébastien Levert |
| [Tech Support agent using TypeSpec for Microsoft 365 Copilot](./samples/da-typespec-tech-support) | This sample demonstrates how to build a declarative agent for Microsoft 365 Copilot using TypeSpec for Microsoft 365 Copilot that allows you ground responses in WebSearch, SharePoint and Copilot connectors | Sébastien Levert |
| [TechPulse - Custom Engine Agent for Real-Time Technology News (JS)](./samples/cea-techpulse-js) | An intelligent tech news companion powered by Microsoft 365 Agents SDK and Model Context Protocol (MCP) | Ajay Jadhav |
| [TechPulse - Custom Engine Agent for Real-Time Technology News (C#)](./samples/cea-techPulse-csharp) | An intelligent tech news companion powered by Microsoft 365 Agents SDK and Semantic Kernel | Ajay Jadhav |
| [TechPulse - Custom Engine Agent for Real-Time Technology News (Python)](./samples/cea-techpulse-python) | An intelligent tech news companion powered by Microsoft 365 Agents SDK and Model Context Protocol (MCP) | Ajay Jadhav |
| [The M365 Roadmap Features Tracker agent shows how users can easily stay up to date with the latest Microsoft 365 roadmap features.](./samples/da-m365-roadmap-tracker) | The M365 Roadmap Features Tracker agent shows how users can easily stay up to date with the latest Microsoft 365 roadmap features. It integrates a Microsoft Graph Connector to monitor and deliver the latest updates, offering a hands-free solution for staying informed. | Mohammad Amer |
| [Trey Research C#](./samples/cext-trey-research-csharp) | This sample demonstrates how to create an agent that interacts with a consulting API to provide information about consultants and projects. | Bob German |
| [Trey Research Python](./samples/da-trey-research-python) | A declarative agent with an API plugin backed by Python Azure Functions for information about consultants and projects. | Bob German, Jegadeesh-MSFT, Ajay Jadhav |
| [Trey Research TS Auth](./samples/da-trey-research-auth-js) | This sample demonstrates how to create an agent that interacts with a protected consulting API to provide information about consultants and projects. | Bob German, Garry Trinder |
| [Trey Research TypeScript](./samples/da-trey-research) | This sample demonstrates how to create an agent that interacts with a consulting API to provide information about consultants and projects. | Bob German, Garry Trinder |
| [Trey Research TypeSpec](./samples/da-typespec-trey-research) | This sample demonstrates how to create an agent that interacts with a consulting API to provide information about consultants and projects. | Bob German, Rabia Williams |
| [Invoking Power Automate Agent using TypeSpec for Microsoft 365 Copilot](./samples/da-typespec-powerautomate) | A declarative agent that triggers a Power Automate flow using TypeSpec and OAuth 2 authentication. | Reshmee Auckloo |
| [Visual Mind agent Visualizer Assistant](./samples/da-visual-mind-agent) | The Visual Mind agent is a Visualizer Assistant that will help the user with tasks related to creating clear, structured, and engaging visuals using Mermaid.js code. | Mohammad Amer |
| [Writing Coach Declarative Agent for Microsoft 365 Copilot Sample](./samples/da-WritingCoach) | First Party Declarative Agent Writing Coach shared as a sample | Phi-Lay NGUYEN |<!-- end_sample_list -->

</details>

## Have issues or questions?

If you've got questions or experience an issue with any of the samples in this repo, please [create an issue](https://github.com/pnp/copilot-pro-dev-samples/issues/new).

## Authors

This repository's contributors are all community members who volunteered their time to share code samples.

[Meet the sample contributors](https://pnp.github.io/copilot-pro-dev-samples/contributors/).

## Contributions

Samples are shared by Microsoft teams and the [Microsoft 365 & Power Platform Community](https://aka.ms/community/home). You can help by contributing a sample, improving documentation and screenshots, reporting issues, or reviewing someone else's work.

Read the [contribution guidance](./CONTRIBUTING.md) before submitting a pull request.

Start with the matching [project template](./templates), complete the metadata and README, include a real screenshot, and submit one sample per pull request. Read the [gallery contribution guide](https://pnp.github.io/copilot-pro-dev-samples/contributing/) for a quick checklist.

[![Microsoft 365 and Power Platform Community contributor badge](./site/public/images/contributor-badge.webp)](https://aka.ms/community/recognition)

Learn about [community recognition](https://aka.ms/community/recognition) for sharing your work.

## Sample assets and community resources

Each sample includes an `assets` folder with its gallery metadata and screenshots. Keep these assets in the sample folder, reference them from `assets/sample.json`, and provide meaningful alternative text. See the [asset guidance](./CONTRIBUTING.md#assets) for details.

- [Project templates](./templates) help you start with the correct sample structure.
- [Sharing is Caring](https://pnp.github.io/sharing-is-caring/) offers free guidance on contributing to open source.
- [Community home](https://aka.ms/community/home) connects you with calls, learning opportunities, and other community projects.
- [Gallery brand assets](./site/public/images) and their [provenance](./site/public/images/ASSET-PROVENANCE.md) document the design shared with the other community galleries.

## Join the community calls

Stay up to date with the latest Copilot, Microsoft 365, and Power Platform topics by joining our weekly community calls. Everyone is welcome. Come to learn, ask questions, and connect with the community.

[View the call schedule and download the recurring invites](https://aka.ms/community/calls) so you don't miss an upcoming call.

Built something worth sharing? [Request a community demo slot](https://aka.ms/community/request/demo). First-time presenters are welcome.

## Code of Conduct

This repository has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

> Sharing is caring!

![](https://m365-visitor-stats.azurewebsites.net/copilot-pro-dev-samples/README.md)
