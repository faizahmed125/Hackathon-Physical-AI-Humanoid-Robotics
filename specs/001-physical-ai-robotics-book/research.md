# Research for Physical AI & Humanoid Robotics Book

## Introduction

This document outlines the research tasks required to clarify technical unknowns and inform key decisions for the "Physical AI & Humanoid Robotics — A Complete Guide" book.

## Research Tasks

### 1. Recommended ROS 2 Distro

**Task**: Research the most suitable ROS 2 distribution (Humble vs. Iron) for educational content focused on physical AI and humanoid robotics, considering stability, long-term support, and compatibility with other tools (Gazebo, Isaac Sim).

### 2. Isaac Sim Deployment Options

**Task**: Investigate Isaac Sim deployment options (on-premise vs. cloud) within an educational context. Analyze implications for students regarding hardware requirements, accessibility, cost, and setup complexity.

### 3. Hardware Configurations for Examples

**Task**: Determine minimum and ideal hardware configurations required for students to run the book's code examples and simulations effectively. This includes recommendations for CPU, GPU (NVIDIA), RAM, and storage.

## Research Outcomes (To be filled during research phase)

### 1. Chosen ROS 2 Distro

*   **Decision**: ROS 2 Humble Hawksbill
*   **Rationale**: ROS 2 Humble is a Long-Term Support (LTS) release with support until May 2027. This provides a stable and reliable platform for an educational book, ensuring that the content remains relevant and supported for years to come. ROS 2 Iron, in contrast, is not an LTS release and has a much shorter support window, making it less suitable for a book that aims to be a long-term resource.
*   **Alternatives Considered**: ROS 2 Iron Irwini. This was rejected due to its non-LTS status and shorter support window.

### 2. Isaac Sim Deployment Recommendation

*   **Decision**: Cloud Deployment (Primary Recommendation)
*   **Rationale**: Cloud deployment of Isaac Sim offers significant advantages for an educational setting. It provides students with access to powerful simulation tools from any location with an internet connection, removing the need for high-end personal computers. This approach also offers scalability for varying class sizes and reduces the IT maintenance burden on the institution. While recurring costs must be managed, the accessibility and flexibility of a cloud-based solution make it the most practical choice for this book.
*   **Alternatives Considered**: On-premise deployment. This is a suitable option for institutions that have already invested in powerful GPU-equipped workstations, but it is not the primary recommendation due to high upfront costs and limited accessibility for students.

### 3. Hardware Configuration Recommendations

*   **Decision**: Provide both minimum and recommended hardware configurations to students, with a strong emphasis on the GPU requirements for Isaac Sim.

*   **Rationale**: The hardware requirements for Isaac Sim are significant and represent the primary bottleneck for students. Providing two tiers of recommendations allows students with a wider range of hardware to participate, while setting realistic expectations for performance.

*   **Alternatives Considered**: Only providing a single, high-end "recommended" spec. This was rejected as it would exclude many students who may have access to hardware that meets the minimum, if not ideal, requirements.

#### Minimum Hardware Configuration:
*   **OS**: Ubuntu 22.04 (64-bit)
*   **CPU**: Intel Core i7 (7th Gen) or AMD Ryzen 5 (4-core)
*   **RAM**: 32GB
*   **GPU**: NVIDIA GeForce RTX 3070 (8GB VRAM) with RT Cores
*   **Storage**: 100GB SSD

#### Recommended Hardware Configuration:
*   **OS**: Ubuntu 22.04 (64-bit)
*   **CPU**: Intel Core i7 (9th Gen) or AMD Ryzen 7 (8-core)
*   **RAM**: 64GB
*   **GPU**: NVIDIA GeForce RTX 4080 (16GB VRAM) with RT Cores
*   **Storage**: 500GB SSD
