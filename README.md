# Risk-Intelligence-Executive-Narrator-by-Inspira

Building a custom Microsoft Security Copilot agent to transform technical security incidents into executive-ready risk narratives and stakeholder communications for Microsoft Sentinel and Microsoft Defender XDR.

## Description

The Risk Intelligence Executive Narrator is a deterministic, read-only Microsoft Security Copilot custom agent designed to generate executive-focused security briefings from Microsoft Sentinel and Microsoft Defender XDR incidents.

The agent analyzes incident severity, attack progression, affected assets, business impact, and threat intelligence to produce concise narratives suitable for CISOs, SOC managers, executives, and business stakeholders.

The agent applies evidence-based reasoning and converts technical findings into business language without requiring deep security expertise.

## Business Requirements

- Standardized executive cyber risk communication.
- Faster executive decision-making during incidents.
- Reduced manual effort in preparing stakeholder briefings.
- Improved visibility into business impact and cyber risk.
- Consistent communication across SOC and leadership teams.
- Read-only and production-safe architecture.

## Prerequisites

- Microsoft Security Copilot
- Microsoft Sentinel
- Microsoft Defender XDR

### Required Skillsets

- Generic
- Fusion
- Sentinel
- M365
- Threat Intelligence

## Running the Agent

### Inputs

- Microsoft Sentinel Incident ID
- Microsoft Defender XDR Incident ID

The agent automatically detects the source platform and retrieves the appropriate incident context.

## Workflow

The agent performs:

- Incident retrieval
- Source detection
- Business impact assessment
- Threat intelligence enrichment
- MITRE ATT&CK summarization
- Risk narrative generation
- Executive communication generation

## Output Structure

Every successful execution generates:

- Executive Summary
- Incident Overview
- Business Impact Assessment
- Risk Narrative
- Threat Intelligence Insights
- MITRE ATT&CK Summary
- Affected Assets
- Recommendations
- Executive Briefing

## Security and Architecture Guardrails

- Read-only enforcement
- No containment actions
- No incident modifications
- No fabricated evidence
- Evidence-based reasoning only
- Automatic source detection
- Production-safe architecture

## Supported Use Cases

- Executive cyber briefings
- CISO reporting
- Leadership communications
- Board-level summaries
- Business impact analysis
- Risk communication workflows

## Intended Outcome

The Risk Intelligence Executive Narrator enables organizations to translate technical incidents into clear, concise, and business-focused narratives that help executives understand risk, impact, and recommended actions.
