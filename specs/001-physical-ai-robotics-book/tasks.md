# Tasks: Physical AI & Humanoid Robotics — A Complete Guide

**Input**: Design documents from `/specs/001-physical-ai-robotics-book/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Single project**: `src/`, `tests/` at repository root
- **Web app**: `backend/src/`, `frontend/src/`
- **Mobile**: `api/src/`, `ios/src/` or `android/src/`
- Paths shown below assume single project - adjust based on plan.md structure

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Docusaurus project initialization and basic structure

- [X] T001 Initialize Docusaurus project (e.g., `npx create-docusaurus@latest my-website classic --typescript`)
- [X] T002 Configure Docusaurus `docusaurus.config.js` for sidebar navigation and basic theme.
- [X] T003 Create base directory structure: `docs/`, `src/`, `static/` as per plan.md project structure.
- [X] T004 [P] Create example code directories in `src/`: `ros2_examples/`, `gazebo_unity_examples/`, `isaac_examples/`, `vla_examples/`, `capstone_examples/`.
- [X] T005 Configure Docusaurus for GitHub Pages deployment in `docusaurus.config.js`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Research and key decisions that MUST be complete before content creation

- [X] T006 [P] Research recommended ROS 2 distro (Humble vs Iron) and update `specs/001-physical-ai-robotics-book/research.md`.
- [X] T007 [P] Research Isaac Sim deployment options (on-prem vs. cloud) and update `specs/001-physical-ai-robotics-book/research.md`.
- [X] T008 [P] Research minimum and ideal hardware configurations and update `specs/001-physical-ai-robotics-book/research.md`.
- [X] T009 Consolidate research findings and make final decisions for ROS 2 distro, Isaac Sim workflows, and hardware configurations.
- [X] T010 Document decisions in `specs/001-physical-ai-robotics-book/plan.md` or as separate ADRs.
- [X] T011 [P] Define detailed Docusaurus structure, sidebar layout, and folder naming conventions for `docs/`.

**Checkpoint**: Foundation ready - content creation can now begin in parallel

---

## Phase 3: User Story 1 - Module 1 Setup (P1) 🎯 MVP

**Goal**: A student can set up a complete ROS 2 development environment, create a workspace, and run a basic "hello world" publisher/subscriber node.

**Independent Test**: Student can compile and run ROS 2 workspace, see "hello world" message between nodes.

### Implementation for User Story 1

- [X] T012 [US1] Create `docs/module1/` directory.
- [X] T013 [US1] Create `docs/module1/intro-ros2.md` chapter (Learning objectives, key concepts of ROS 2).
- [X] T014 [US1] Create `docs/module1/ros2-env-setup.md` chapter (Step-by-step guide for Ubuntu 22.04 + ROS 2 installation).
- [X] T015 [US1] Create `docs/module1/ros2-workspace.md` chapter (Step-by-step guide for creating ROS 2 workspace).
- [X] T016 [US1] Create `docs/module1/hello-world.md` chapter (Code examples for ROS 2 Python publisher/subscriber).
- [X] T017 [US1] [P] Develop and test ROS 2 Python "hello world" code example in `src/ros2_examples/`.
- [X] T018 [US1] Validate code examples in `src/ros2_examples/` on Ubuntu 22.04 with chosen ROS 2 distro.
- [X] T019 [US1] Add diagrams (placeholder images) and practice tasks to Module 1 chapters.

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - Digital Twin Simulation (P2)

**Goal**: A student can launch a Gazebo simulation of a simple humanoid robot and visualize it in RViz.

**Independent Test**: Student can launch Gazebo simulation and see robot model in both Gazebo and RViz.

### Implementation for User Story 2

- [X] T020 [US2] Create `docs/module2/` directory.
- [X] T021 [US2] Create initial chapters for Module 2 (e.g., `docs/module2/intro-sim.md`, `docs/module2/gazebo-setup.md`, `docs/module2/robot-model.md`).
- [X] T022 [US2] Add step-by-step guides and code examples for Gazebo/Unity setup and basic robot simulation.
- [X] T023 [US2] Add instructions for visualizing robot in RViz.
- [X] T024 [US2] [P] Develop and test Gazebo/Unity simulation code examples in `src/gazebo_unity_examples/`.
- [X] T025 [US2] Validate code examples in `src/gazebo_unity_examples/` on Ubuntu 22.04 with Gazebo/Unity.
- [X] T026 [US2] Add diagrams (placeholder images) and practice tasks to Module 2 chapters.

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - AI-Powered Navigation (P3)

**Goal**: A student can use the NVIDIA Isaac Sim to implement a basic SLAM and navigation pipeline for the humanoid robot.

**Independent Test**: Student can set a navigation goal in Isaac Sim and the robot will autonomously navigate to it.

### Implementation for User Story 3

- [ ] T027 [US3] Create `docs/module3/` directory.
- [ ] T028 [US3] Create initial chapters for Module 3 (e.g., `docs/module3/intro-isaac.md`, `docs/module3/slam-nav.md`).
- [ ] T029 [US3] Add step-by-step guides and code examples for NVIDIA Isaac Sim setup, SLAM, and navigation.
- [ ] T030 [US3] [P] Develop and test NVIDIA Isaac Sim code examples for SLAM and navigation in `src/isaac_examples/`.
- [ ] T031 [US3] Validate code examples in `src/isaac_examples/` on Ubuntu 22.04 with NVIDIA Isaac Sim.
- [ ] T032 [US3] Add diagrams (placeholder images) and practice tasks to Module 3 chapters.

**Checkpoint**: All user stories should now be independently functional

---

## Phase 6: User Story 4 - Voice-to-Action Pipeline (P4)

**Goal**: A student can give a voice command to the robot, which is then interpreted by an LLM and executed by the robot's control system.

**Independent Test**: Student can say "pick up the cube" and the robot will navigate to the cube and pick it up.

### Implementation for User Story 4

- [ ] T033 [US4] Create `docs/module4/` directory.
- [ ] T034 [US4] Create initial chapters for Module 4 (e.g., `docs/module4/intro-vla.md`, `docs/module4/whisper-llm.md`, `docs/module4/robot-action.md`).
- [ ] T035 [US4] Add step-by-step guides and code examples for VLA pipeline integration (Whisper, LLM, ROS 2 control).
- [ ] T036 [US4] [P] Develop and test VLA pipeline code examples in `src/vla_examples/`.
- [ ] T037 [US4] Validate code examples in `src/vla_examples/` on Ubuntu 22.04 with VLA pipeline.
- [ ] T038 [US4] Add diagrams (placeholder images) and practice tasks to Module 4 chapters.

**Checkpoint**: All user stories should now be independently functional

---

## Phase 7: Capstone Project

**Purpose**: Integrate all modules into a coherent voice-to-action pipeline.

### Implementation for Capstone Project

- [ ] T039 Create `docs/capstone/` directory.
- [ ] T040 Create chapters for Capstone Project, guiding the student through integrating all modules.
- [ ] T041 Develop and test the integrated capstone project code in `src/capstone_examples/`.
- [ ] T042 Validate the capstone project produces a working simulation pipeline: Whisper → LLM Planner → ROS 2 → Navigation → Perception → Manipulation.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T043 Create `docs/appendices/` directory.
- [ ] T044 Create `docs/appendices/hardware.md` chapter (Hardware requirements and recommendations).
- [ ] T045 Create `docs/appendices/troubleshooting.md` chapter.
- [ ] T046 Create `docs/appendices/glossary.md` chapter.
- [ ] T047 Proofread all book content for clarity, consistency, and technical accuracy.
- [ ] T048 Ensure APA citation style is applied consistently throughout the book.
- [ ] T049 Verify Flesch-Kincaid grade level (10-12) of the entire book.
- [ ] T050 Deploy Docusaurus site to GitHub Pages (`npm run deploy`).
- [ ] T051 Conduct a final review of the entire book against the project's success criteria.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all content creation
- **User Stories (Phase 3-6)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3 → P4)
- **Capstone (Phase 7)**: Depends on all User Stories (Phases 3-6) being largely complete.
- **Polish (Phase 8)**: Depends on all content (Phases 3-7) being largely complete.

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories.
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - No direct dependencies on US1, but builds on ROS 2 environment.
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - No direct dependencies on US1/US2.
- **User Story 4 (P4)**: Can start after Foundational (Phase 2) - No direct dependencies on US1/US2/US3.

### Within Each User Story

- Content creation (chapters) should precede code development and validation within a story.
- Code development and testing for a chapter should be completed before final validation of that chapter.

### Parallel Opportunities

- All tasks marked [P] can run in parallel.
- Content creation for different modules (User Stories) can largely happen in parallel after the Foundational phase, given different authors.
- Code development for different modules can largely happen in parallel.

---

## Implementation Strategy

### Incremental Delivery

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational → Foundation ready (Research and Key Decisions made)
3. Complete Phase 3: User Story 1 → Test independently → Content ready for Module 1.
4. Complete Phase 4: User Story 2 → Test independently → Content ready for Module 2.
5. Complete Phase 5: User Story 3 → Test independently → Content ready for Module 3.
6. Complete Phase 6: User Story 4 → Test independently → Content ready for Module 4.
7. Complete Phase 7: Capstone Project → Test integrated pipeline.
8. Complete Phase 8: Polish & Cross-Cutting Concerns → Final book.

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together.
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
   - Developer D: User Story 4
3. Capstone and Polish phases can then be handled by an integration lead or shared effort.

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Commit after each task or logical group
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
