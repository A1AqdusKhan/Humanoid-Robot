---
id: 1
title: Set Project Constitution and Standards
stage: constitution
date: 2025-12-09
surface: agent
model: gemini-pro
feature: none
branch: main
user: user
command: sp.constitution
labels: ["constitution", "project-standards"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - hackathon/.specify/memory/constitution.md
  - hackathon/history/prompts/constitution/1-set-project-constitution-and-standards.constitution.prompt.md
tests:
---

## Prompt

1. Technical Accuracy (High-Fidelity Robotics & AI Standards)

All explanations of ROS 2, Gazebo, Unity, NVIDIA Isaac, VSLAM, Nav2, sensors, humanoid motion, and VLA systems must be validated against authoritative documentation.

Use primary references: ROS 2 docs, Isaac Sim docs, IEEE robotics papers, OpenAI + NVIDIA SDK references.

No invented APIs, commands, or architecture.

2. Clarity for the Target Audience

Book must be readable by upper-undergraduate to early-graduate students in robotics or AI (Flesch-Kincaid grade 10–12).

Diagrams, examples, and code blocks must be pedagogically structured.

All modules must clearly connect theory → implementation → deployment.

3. Spec-Driven Consistency

All chapters must follow the project specification exactly:

Built using Docusaurus.

Written and scaffolded using Spec-Kit Plus.

Generated and edited iteratively through Claude Code workflows.

Keep terminology, formatting, and chapter structure consistent across modules.

4. Reproducibility

Every tutorial, code example, and configuration must be executable end-to-end:

ROS 2 packages must build.

Gazebo/Isaac simulations must run.

RAG chatbot backend must launch and respond correctly.

Record all environment details (versions, dependencies, hardware assumptions).

Key Standards
1. Source & Verification Requirements

All factual claims must be traceable to verifiable documentation.

At least 50% of sources must be peer-reviewed robotics/AI/ML papers (IEEE, ACM, IJRR, CoRL, RSS).

Remaining sources must be authoritative technical docs (ROS, NASA, NVIDIA, OpenAI, Qdrant, Postgres).

2. Citation Format

Mandatory APA style for all citations.

Each chapter must contain references + appendix with external links.

3. Writing & Structure

Maintain a cohesive book flow:

Module 1: ROS 2

Module 2: Gazebo & Unity Digital Twin

Module 3: NVIDIA Isaac Perception/Navigation

Module 4: Vision-Language-Action (VLA)

Capstone: Autonomous Humanoid Robot

Clearly mark:

Learning objectives

Prerequisites

Code listings

Expected outputs

4. Code Integrity

All code examples must be tested for:

Syntax correctness

Build/run success

Consistency with the explanations surrounding them

RAG Chatbot Standards
1. Architecture Requirements

Must use:

FastAPI backend

Neon Serverless Postgres for metadata & logs

Qdrant Cloud (Free Tier) for vector storage

OpenAI Agents/ChatKit SDK for LLM orchestration

Chatbot must:

Answer questions using book content only

Support “select text → ask about it” contextual querying

Provide citations to exact book locations

2. Evaluation Metrics

Hallucination rate < 3% (manual evaluation across 50 queries)

Latency < 1.5s for RAG pipeline (where possible)

Perfect grounding: chatbot must never answer outside retrieved text

Constraints
1. Book Requirements

Minimum 50,000–70,000 words total
(≈ 12–20 chapters depending on depth)

Must build and deploy successfully to GitHub Pages.

All chapters must be structured using Spec-Kit Plus templates.

2. Chatbot Requirements

Fully integrated into the published Docusaurus site.

Must run locally and on cloud deployments.

3. Prohibited

No hallucinated robotics concepts.

No unverifiable system architectures.

No lifting content from proprietary textbooks.

Success Criteria
Technical Success

Book builds cleanly; all links, code blocks, and diagrams load.

RAG chatbot passes end-to-end functional tests:

Retrieval

Context injection

Answer grounding

Citation to book text

Academic & Writing Quality

All claims are verifiable and cited.

APA citations validated.

Clarity meets grade 10–12 readability.

Zero plagiarism detected.

Robotics & AI Fidelity

ROS 2 nodes compile and run.

Gazebo/Unity simulations function as described.

Isaac Sim pipelines generate correct perception/navigation.

VLA pipeline successfully maps:

Voice → text → plan → ROS actions

Capstone humanoid robot completes required pipeline:

Voice command → planning → navigation → object recognition → manipulation

## Response snapshot

Constitution acknowledged. I will adhere to these principles. Awaiting your next command.

## Outcome

- ✅ Impact: High - Establishes foundational rules for all subsequent work.
- 🧪 Tests: None run.
- 📁 Files: Created constitution file and PHR.
- 🔁 Next prompts: Awaiting user command.
- 🧠 Reflection: The constitution provides clear and detailed guidelines, which will be crucial for project success. Storing it in `.specify/memory/constitution.md` and creating a PHR aligns with the Spec-Driven Development process outlined in the context.

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): null
- Next experiment (smallest change to try): None
