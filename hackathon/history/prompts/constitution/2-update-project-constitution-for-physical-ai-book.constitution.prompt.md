---
id: 2
title: Update project constitution for Physical AI book
stage: constitution
date: 2025-12-27
surface: agent
model: Gemini
feature: none
branch: main
user: cli-user
command: /sp.constitution update
labels: [constitution, project-standards]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - hackathon/.specify/memory/constitution.md
tests:
  (none)
---

## Prompt

/sp.constitution update

Project: Physical AI & Humanoid Robotics – Embodied Intelligence Systems

Book Goal:
Produce a unified, academically rigorous yet practice-oriented book on Physical AI and Humanoid Robotics. The book bridges the gap between AI software systems and embodied robotic intelligence, enabling students to design, simulate, and deploy humanoid robots in simulated and real-world environments using ROS 2, Gazebo, Unity, and NVIDIA Isaac.

Target Audience:
- Advanced undergraduate and graduate students
- AI and Computer Science students with basic ML knowledge
- Robotics practitioners transitioning from purely digital AI

Core Principles:
- Technical accuracy verified against primary documentation and peer-reviewed sources
- Clear explanations suitable for readers with a computer science background
- Reproducibility through open tools, code snippets, and traceable references
- Engineering rigor aligned with real-world robotic constraints
- Educational clarity with conceptual grounding and applied examples

Key Standards:
- All factual and technical claims must be verifiable
- Prefer official documentation (ROS 2, NVIDIA Isaac, OpenAI, Unity) and peer-reviewed robotics research
- Citation style: APA
- Minimum 50% of references must be peer-reviewed papers or academic sources
- Zero plagiarism tolerance across all chapters
- Writing readability: Flesch–Kincaid Grade 10–12
- Code examples must be minimal, correct, and reproducible

Book Structure Constraints:
- Total length: 5,000–7,000 words
- Minimum 15 cited sources
- Modular chapter structure aligned with curriculum modules
- Output format: Docusaurus-compatible Markdown
- Final deployment: GitHub Pages via Spec-Kit Plus
- Citations must be embedded and traceable

Required Technical Scope:
- Physical AI and Embodied Intelligence fundamentals
- ROS 2 architecture: nodes, topics, services, rclpy
- URDF modeling for humanoid robots
- Physics-based simulation using Gazebo
- Digital twins and human-robot interaction using Unity
- Sensor simulation: LiDAR, depth cameras, IMUs
- NVIDIA Isaac Sim for photorealistic simulation and synthetic data
- Isaac ROS for VSLAM and hardware-accelerated perception
- Nav2 for humanoid navigation and path planning
- Vision-Language-Action (VLA) systems
- Voice-to-action pipelines using OpenAI Whisper
- LLM-driven cognitive planning for robotics
- End-to-end autonomous humanoid capstone system

Module Alignment:
- Module 1: The Robotic Nervous System (ROS 2)
- Module 2: The Digital Twin (Gazebo & Unity)
- Module 3: The AI-Robot Brain (NVIDIA Isaac)
- Module 4: Vision-Language-Action (VLA)
- Capstone: Autonomous Humanoid Robot

Writing Rules:
- No unsupported claims
- No speculative future statements without citations
- Explain physical-world constraints (latency, noise, dynamics)
- Maintain academic tone with practical engineering insights
- Avoid marketing language
- Define all technical terms on first use

Success Criteria:
- All claims are source-backed and fact-checked
- Zero plagiarism detected
- Technically accurate and reproducible
- Successfully builds and deploys via Spec-Kit Plus + Docusaurus
- Serves as a complete capstone-level learning resource for Physical AI

## Response snapshot

Constitution updated successfully.

## Outcome

- ✅ Impact: Updated the project's core principles and standards.
- 🧪 Tests: None
- 📁 Files: 1 file modified (`hackathon/.specify/memory/constitution.md`)
- 🔁 Next prompts: Further commands based on the new constitution.
- 🧠 Reflection: The constitution provides a strong foundation for the project.

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): n/a
- Prompt variant (if applicable): n/a
- Next experiment (smallest change to try): n/a
