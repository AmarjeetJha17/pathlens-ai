# PathLens AI

**See barriers. Enable accessibility.**

Build with Gemini: Pune Metro Edition | Civic and Community Tools

> Stage 1 concept proposal. No working prototype, deployed service or measured results are claimed. Prototype development is planned for the hackathon on 5 December 2026.

## Problem
Blocked footpaths, inaccessible ramps, damaged tactile paving and unsafe crossings can prevent independent mobility, especially for people with disabilities and older pedestrians. Manual reporting can omit useful evidence and accessibility context.

## Proposed solution
PathLens AI will convert a street photograph, a citizen description and a confirmed location into an evidence-linked accessibility report. Gemini will identify visible potential barriers, describe likely impact and generate reports in Marathi, Hindi and English. Citizens will review findings before saving them. A dashboard will aggregate reports by category, location and suggested inspection priority.

## Proposed architecture
Photo + text + confirmed location → Gemini multimodal structured output → schema validation and citizen review → Firestore → civic dashboard. React and FastAPI are planned, with Google AI Studio for development and Google Cloud Run for deployment.

## MVP and safeguards
- Image-to-report workflow with visible evidence and uncertainty.
- Explainable, rule-based suggested priority; no formal compliance certification.
- Human confirmation, minimal personal data, no face or number-plate identification; avoid retaining unnecessary images.
- Dashboard with issue counts and categories; clearly label sample data.

Future scope: geographic clustering, duplicate detection, voice reporting and before/after evidence comparison. Official grievance integration would require authorization.

## Evaluation plan
Test representative barrier and no-barrier photographs, compare classifications with human labels, measure reporting time and review multilingual outputs with speakers. No performance or impact measurements are available yet.

## Links and status
Live Cloud Run service, application source code and demo video: pending hackathon development. This repository is intended for planning documents only before the event.

[Official event](https://gdg.community.dev/events/details/google-gdg-pune-presents-build-with-gemini-pune-metro-edition-a-sprint-hackathon-on-a-moving-pune-metro-train/) · [Gemini API documentation](https://ai.google.dev/gemini-api/docs)
