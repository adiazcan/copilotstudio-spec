# GitHub Copilot Instructions

## Priority Guidelines

When generating or modifying files in this repository, follow this priority order:

1. Match existing Copilot Studio YAML patterns exactly.
2. Preserve schema and topic identifiers already used in this repo.
3. Keep changes minimal and localized to the target topic/agent file.
4. Prefer consistency with surrounding files over generic best practices.

## Repository Technology Profile

This repository is a Copilot Studio specification project, not an application source-code repo.

- Primary format: `.mcs.yml`
- Primary schema marker at file top: `CopilotStudio`
- Main object kinds in use:
  - `GptComponentMetadata` (agent metadata)
  - `AdaptiveDialog` (topics)
  - `KnowledgeSourceConfiguration` (knowledge sources)
- Observed template/version indicator: `template: default-2.1.0` in `Employee HR Assistant/settings.mcs.yml`
- Observed model hint: `aISettings.model.kind: CurrentModels` with `modelNameHint: GPT5Chat` in `Employee HR Assistant/agent.mcs.yml`

Do not introduce language/framework guidance for .NET, Java, Python, TypeScript, etc. unless such files appear in this repository.

## Folder and File Conventions

Current structure:

- `Employee HR Assistant/agent.mcs.yml`: agent-level behavior and conversation starters
- `Employee HR Assistant/settings.mcs.yml`: environment/settings and template declaration
- `Employee HR Assistant/topics/*.mcs.yml`: dialog topics and system topics
- `Employee HR Assistant/knowledge/*.mcs.yml`: knowledge source configuration

Naming patterns to preserve:

- Topic filenames use PascalCase words without spaces, e.g. `ConversationStart.mcs.yml`, `StartOver.mcs.yml`.
- Topic references use fully qualified schema names, e.g. `crbb6_employeeHrAssistant.topic.Escalate`.
- Action IDs are preserved as stable string IDs and should not be rewritten unless required by the edit.

## YAML Authoring Rules

When editing `.mcs.yml` files:

- Keep the first-line schema marker `CopilotStudio`.
- Preserve indentation, key casing, and key names exactly (`kind`, `beginDialog`, `actions`, `intent`, etc.).
- Do not rename existing variables with scopes like `Topic.*`, `System.*`, or `init:Topic.*`.
- Maintain expression syntax exactly as used in repo (examples: `=System.FallbackCount < 3`, `=!IsBlank(Topic.Answer)`).
- Keep trigger types unchanged unless explicitly requested (`OnRecognizedIntent`, `OnUnknownIntent`, `OnError`, `OnSignIn`, `OnSystemRedirect`, `OnConversationStart`, `OnEscalate`, `OnSelectIntent`).

## Dialog and Behavior Patterns

Follow established interaction patterns seen in topics:

- Use `ConditionGroup` for branching logic with `conditions` and `elseActions`.
- Use `Question` + `BooleanPrebuiltEntity` for yes/no confirmations.
- Use `BeginDialog`/`ReplaceDialog` for handoff between topics.
- Use `CancelAllDialogs` or `EndConversation` only where dialog lifecycle control is intended.
- For unknown input handling, preserve the existing fallback escalation threshold behavior (`System.FallbackCount < 3`).

## Error and Telemetry Patterns

When touching error handling:

- Keep `OnError` structure with test-mode branching (`System.Conversation.InTestMode`).
- Preserve timestamp generation pattern: `=Text(Now(), DateTimeFormat.UTC)`.
- Preserve telemetry logging action (`LogCustomTelemetryEvent`) and property payload shape unless a requirement says otherwise.

## Content and Response Style Constraints

When generating assistant-facing text content in this repo:

- Keep messages concise and professional.
- Avoid speculative, legal, financial, or medical advice language (consistent with `agent.mcs.yml` instructions).
- Prefer plain conversational prompts already used in system topics.
- Do not introduce new policy claims not grounded in existing knowledge/topic content.

## Knowledge Source Patterns

For knowledge files:

- Preserve `kind: KnowledgeSourceConfiguration` and source structure.
- Keep Dataverse structured search source shape intact (`kind: DataverseStructuredSearchSource`, `skillConfiguration: ...`).
- Do not invent new knowledge source types unless explicitly requested.

## Change Scope and Safety

- Make the smallest possible change to satisfy the request.
- Do not reformat unrelated blocks.
- Do not add new files, topics, or capabilities unless asked.
- If a requested pattern conflicts with existing files, favor existing repository patterns and call out the conflict.

## Context Files Priority

There is currently no `.github/copilot/` standards bundle (such as `architecture.md`, `tech-stack.md`, `coding-standards.md`, `exemplars.md`) beyond this file.

If additional guidance files are added later, prioritize them in this order:

1. `.github/copilot/coding-standards.md`
2. `.github/copilot/architecture.md`
3. `.github/copilot/tech-stack.md`
4. `.github/copilot/exemplars.md`

## Practical Examples from This Repository

- Unknown intent + generative answer pattern: `Employee HR Assistant/topics/Search.mcs.yml`
- Fallback with escalation handoff: `Employee HR Assistant/topics/Fallback.mcs.yml`
- Error capture and telemetry logging: `Employee HR Assistant/topics/OnError.mcs.yml`
- Conversation reset flow: `Employee HR Assistant/topics/StartOver.mcs.yml` and `Employee HR Assistant/topics/ResetConversation.mcs.yml`

Always mirror these local examples before introducing any new structure.