# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
# NAME: SURJITH D
# REGISTER NUMBER: 212223043006
# DATE: 07/12/2026

# AIM

To design, execute, and evaluate seven different prompt engineering patterns, including Zero-Shot Prompting, Few-Shot Prompting, Chain-of-Thought Prompting, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting. The generated responses are compared using different AI platforms and evaluated based on Reasoning, Correctness, and Token Usage.

# INTRODUCTION

Prompt Engineering is the process of designing and structuring instructions to obtain accurate, relevant, and meaningful responses from Artificial Intelligence tools such as ChatGPT, Claude, and Google Gemini.

Different prompt engineering patterns help AI systems understand user requirements, generate structured responses, solve technical problems, and improve communication between humans and AI models.

This experiment focuses on seven prompting patterns and evaluates their effectiveness using an engineering-based real-world scenario.

ENGINEERING CASE STUDY: AUTONOMOUS DRONE NAVIGATION FOR SEARCH AND RESCUE

# Scenario

During natural disasters such as floods, earthquakes, and landslides, locating people in affected areas becomes difficult and dangerous. An autonomous drone navigation system uses Artificial Intelligence, GPS, cameras, LiDAR, and obstacle-detection sensors to navigate through challenging environments and identify people who require emergency assistance.

The AI-powered drone continuously analyzes its surroundings, detects obstacles, selects safe flight paths, identifies possible survivors, and transmits real-time information to rescue teams.

Target Audience

Robotics and Automation Engineers.

Artificial Intelligence and IoT Students.

Drone Technology Developers.

Embedded Systems Engineers.

Disaster Management Researchers.

Main Objectives

Navigate safely through disaster-affected locations.

Detect obstacles and prevent collisions.

Identify possible survivors using onboard cameras.

Select the shortest and safest available route.

Send real-time location information to rescue teams.

Maintain battery efficiency during navigation.

PROCEDURE – PROMPT DESIGN AND GENERATED OUTPUT

The following seven prompting techniques are designed to examine how different prompt engineering patterns influence AI-generated responses in autonomous drone navigation.

1. # ZERO-SHOT PROMPTING

Definition:

Zero-Shot Prompting is a technique in which the AI model receives a direct instruction or question without being provided with any previous examples. The model generates a response based on the given instruction and its existing knowledge.

# Prompt:

"Explain how an autonomous drone uses Artificial Intelligence and sensors to navigate safely through a disaster-affected area. Mention the role of GPS, cameras, and obstacle detection."

# Generated Output:

An autonomous drone uses GPS to identify its current position and determine its destination. Cameras and distance sensors continuously collect information about nearby objects and obstacles. An AI navigation system processes this information to identify safe paths and avoid collisions. If an obstacle blocks the planned route, the drone calculates an alternative path. It can also capture images of the affected area and transmit important information and location details to the rescue team.

# Observation:

The model generated a relevant and understandable explanation using only the given instruction. It successfully described the role of GPS, cameras, sensors, and Artificial Intelligence without requiring any sample inputs or outputs.

# FEW-SHOT PROMPTING

Definition:

Few-Shot Prompting is a technique in which the AI model is provided with a few sample input and output examples before receiving the actual task. These examples guide the model to follow the expected response format and pattern.

# Prompt:

# Example 1:

Input: Drone detects a tree directly in front of its flight path.

Output: Change direction and select a safe alternative route.

# Example 2:

Input: Drone battery level falls below 20%.

Output: Return to the designated landing or charging location using the safest available route.

Now answer:

Input: Drone detects a damaged building blocking its planned route.

Output:

# Generated Output:

Pause forward movement, maintain a safe distance from the damaged building, and calculate an alternative route around the obstacle. Continue navigation only after confirming that the new route is safe.

# Observation:

The model followed the response pattern demonstrated in the examples and generated a short, action-oriented answer for the new situation. This demonstrates how examples improve consistency and guide the expected output format.

3. # CHAIN-OF-THOUGHT PROMPTING

Definition:

Chain-of-Thought Prompting is a technique that encourages an AI model to organize a complex task into logical steps and present a structured explanation or workflow.

# Prompt:

"An autonomous drone must travel through an earthquake-affected area to locate survivors. Explain the main decision-making steps it should follow to reach the target safely while avoiding obstacles and conserving battery power. Present the final workflow in an ordered sequence."

# Generated Output:

Receive the destination coordinates from the rescue team.

Check the drone's current GPS position and battery level.

Collect surrounding information using cameras and distance sensors.

Identify buildings, trees, electric wires, and other possible obstacles.

Generate a safe route using a path-planning algorithm.

Compare available routes based on distance, safety, and battery usage.

Follow the selected route while continuously monitoring the surroundings.

Recalculate the route whenever an unexpected obstacle is detected.

Capture relevant images and transmit location information to the rescue team.

Return to the designated landing point when the battery reaches its safety limit.

# Observation:

The model presented the drone navigation workflow in a logical sequence. It explained the major operational stages, including GPS positioning, obstacle detection, route planning, survivor identification, and battery management. This makes the process easier to understand and evaluate.

4. # PERSONA PATTERN

Definition:

Persona Pattern is a prompting technique in which a specific professional role or identity is assigned to the AI model. This helps generate responses using the knowledge, terminology, and communication style associated with that role.

# Prompt:

"Act as an experienced Robotics and Autonomous Navigation Engineer. Explain how LiDAR sensors and Artificial Intelligence help a drone avoid obstacles while flying through an unfamiliar environment. Use simple technical language and include practical applications."

# Generated Output:

As a robotics and autonomous navigation engineer, I would explain that LiDAR sensors help drones measure the distance between themselves and surrounding objects using laser signals. The collected distance information is processed by an AI navigation system to understand the environment and identify possible obstacles. The drone can then adjust its direction, altitude, or speed to avoid collisions. This technology is useful in disaster rescue, forest monitoring, infrastructure inspection, and other applications where safe autonomous movement is required.

# Observation:

Assigning a professional engineering persona encouraged the model to use relevant technical terminology and provide an explanation suitable for robotics and automation applications. The response was informative, structured, and easy to understand.

5. # REVERSE PROMPTING

Definition:

Reverse Prompting is a technique in which the AI model is provided with a desired output or expected result and instructed to generate a suitable prompt that could produce that result.

# Prompt:

"A drone successfully travelled through a forest area, avoided trees and electric wires, identified a safe landing location, and transmitted its coordinates to the control station.

Create a detailed AI prompt that could generate this result."

# Generated Output:

"Design an autonomous drone navigation system using Artificial Intelligence, GPS, cameras, and obstacle-detection sensors. The drone should identify trees, electric wires, and other environmental obstacles, calculate a safe flight path, detect suitable landing locations, and transmit its position coordinates to a remote control station. Explain how the system performs these tasks while maintaining flight safety and navigation accuracy."

# Observation:

The model successfully converted the expected system behavior into a structured prompt. It identified the important requirements, technologies, and functions needed to generate the desired output.

6. # GRAPH PROMPTING

Definition:

Graph Prompting is a technique in which the AI model is instructed to represent information, processes, or relationships in a graphical format such as flowcharts, diagrams, or graph structures. It helps visualize complex workflows and decision-making processes.

# Prompt:

"Represent the working process of an autonomous drone navigation system as a flowchart using Mermaid syntax.

Include destination input, GPS positioning, sensor data collection, obstacle detection, path planning, route correction, survivor identification, and safe landing."

# Generated Output:

flowchart TD
    A([Start]) --> B[Receive Destination Coordinates]
    B --> C[Determine GPS Position]
    C --> D[Collect Sensor and Camera Data]
    D --> E[Detect Obstacles]
    E --> F{Obstacle Detected?}
    F -->|Yes| G[Calculate Alternative Route]
    G --> D
    F -->|No| H[Plan Safe Flight Path]
    H --> I[Navigate Towards Destination]
    I --> J[Identify Possible Survivors]
    J --> K[Transmit Location to Rescue Team]
    K --> L{Battery Level Safe?}
    L -->|Yes| D
    L -->|No| M[Return to Safe Landing Point]
    M --> N([End])

Observation:

The model generated a structured flowchart representing the autonomous drone navigation process. It clearly illustrated the major operational stages, decision points, and feedback loops. Graph Prompting makes complex system workflows easier to visualize and understand.

7. # ACTIVE PROMPTING

Definition:

Active Prompting is a technique in which the AI model identifies missing information and asks relevant questions before generating a final response. This helps obtain additional details and improve the relevance of the generated recommendation.

# Prompt:

"Recommend a safe flight route for an autonomous drone operating in a disaster-affected area. Before suggesting a route, ask for any important missing information required to make the decision. Consider distance, obstacles, battery capacity, weather conditions, and destination coordinates."

# Generated Output:

Before suggesting a safe route, I need the following information:

What are the starting and destination coordinates?

What is the total distance between the two locations?

What is the current battery percentage and estimated flight time?

Are there any known obstacles such as damaged buildings, trees, or electric wires?

What are the current weather conditions and wind speed?

Are there any restricted flying zones in the area?

Once these details are available, I can recommend a suitable route by considering obstacle clearance, distance, weather conditions, battery requirements, and flight safety.

Observation:

The model identified the missing information and asked relevant questions before making a recommendation. This technique helps avoid decisions based on incomplete information and improves the quality of AI-generated responses.

# COMPARISON WITH DIFFERENT AI TOOLS

The following table presents an illustrative qualitative comparison of Claude AI, ChatGPT, and Google Gemini based on their response characteristics.

Prompt Type

Claude AI

ChatGPT

Google Gemini

# Zero-Shot

Provides direct and relevant explanations.

Generates clear explanations with useful details.

Produces understandable answers with additional context.

# Few-Shot

Follows the demonstrated response pattern.

Adapts effectively to the given examples.

Maintains the requested output structure.

Chain-of-Thought

Presents organized sequences of steps.

Explains processes using structured steps.

Provides logical steps and supporting details.

Persona Pattern

Uses a natural professional tone.

Adopts the assigned role effectively.

Provides technical explanations in a professional style.

Reverse Prompting

Generates prompts from expected outcomes.

Creates detailed and structured instructions.

Identifies important requirements from the expected output.

Graph Prompting

Produces structured flowchart syntax.

Generates clear workflow diagrams.

Organizes processes into understandable stages.

Active Prompting

Asks relevant questions before responding.

Identifies missing details and requests clarification.

Uses follow-up questions to understand the task.

Note: These are illustrative qualitative observations, not results from a controlled execution of all prompts on every platform.

EVALUATION METHOD: RUBRIC-BASED EVALUATION

Evaluation Criteria

Each AI-generated response is evaluated using three major criteria: Reasoning, Correctness, and Token Usage. The scoring scale ranges from 1 to 5.

Criteria

Excellent (5)

Good (4)

Average (3)

Reasoning

Logical, structured, and complete explanation.

Mostly logical with minor gaps.

Basic explanation with limited detail.

Correctness

Technically accurate and relevant.

Mostly accurate with minor issues.

Contains some incorrect or unclear details.

Token Usage

Concise and uses only necessary information.

Moderate response length.

Unnecessarily lengthy response.

RUBRIC SCORES – COMPARISON OF AI TOOLS (ESTIMATED)

AI Tool

Reasoning

Correctness

Token Usage

Total (/15)

# Claude AI

5

5

5

15

# ChatGPT

5

5

4

14

# Google Gemini

4

5

4

13

# EVALUATION OF EACH PROMPT TYPE (CLAUDE OUTPUTS)

Prompt Type

Reasoning

Correctness

Token Usage

Total (/15)

# Zero-Shot

4

5

5

14

# Few-Shot

4

5

5

14

# Chain-of-Thought

5

5

4

14

# Persona Pattern

4

5

5

14

# Reverse Prompting

4

5

5

14

# Graph Prompting

5

5

4

14

# Active Prompting

5

5

4

14

Note: The scores are illustrative estimates for the experiment record. They are not measurements from a controlled platform test. Token Usage scores represent relative response efficiency, not actual token counts.

# RESULT ANALYSIS

1. Zero-Shot Prompting: Provides immediate answers without examples. It is suitable for general technical questions and simple explanations.

2. Few-Shot Prompting: Improves response consistency by providing sample input and output examples. It is useful for generating predictable and structured responses.

3. Chain-of-Thought Prompting: Organizes complex navigation tasks into logical decision-making steps. It helps explain the overall workflow of autonomous drone operations.

4. Persona Pattern: Generates responses according to a specific professional role. It is useful for technical explanations and engineering-related applications.

5. Reverse Prompting: Creates effective prompts from an expected output. It helps users identify the instructions and requirements needed to achieve a particular result.

6. Graph Prompting: Converts complex processes into flowcharts and diagrams. It makes system architecture, operational stages, and decision-making processes easier to understand.

7. Active Prompting: Identifies missing information and asks relevant questions before providing recommendations. It improves the relevance and completeness of AI-generated responses.

# Overall Analysis:

Each prompting pattern supports a different requirement in autonomous drone navigation. Zero-Shot is suitable for direct explanations, Few-Shot improves consistency, Chain-of-Thought structures complex tasks, Persona Pattern provides professional guidance, Reverse Prompting creates instructions from expected outcomes, Graph Prompting visualizes workflows, and Active Prompting collects missing information before generating recommendations.

# APPLICATIONS

The seven prompting techniques can be applied in several engineering and technology fields:

Autonomous drone navigation and obstacle avoidance.

Robotics and industrial automation.

Artificial Intelligence-based decision support systems.

Disaster management and emergency response.

Smart surveillance and environmental monitoring.

Autonomous vehicles and intelligent transportation.

Engineering workflow visualization and system design.

# CONCLUSION

This experiment explored seven different prompt engineering patterns using an autonomous drone navigation system for search and rescue as an engineering case study.

Zero-Shot Prompting generated direct explanations, Few-Shot Prompting improved response consistency, Chain-of-Thought Prompting organized navigation decisions, and Persona Pattern produced professional engineering explanations. Reverse Prompting generated suitable instructions from expected outcomes, Graph Prompting represented system workflows visually, and Active Prompting identified missing information before providing recommendations.

The rubric-based evaluation considered Reasoning, Correctness, and Token Usage. The comparison demonstrated that different prompting techniques offer different advantages depending on the task requirements.

The experiment highlights that selecting appropriate prompt engineering patterns improves the structure, clarity, relevance, and efficiency of AI-generated responses in robotics, autonomous navigation, and engineering applications.

# RESULT

Thus, seven different prompt engineering patterns, namely Zero-Shot Prompting, Few-Shot Prompting, Chain-of-Thought Prompting, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting, were successfully designed, executed, and evaluated using the Autonomous Drone Navigation for Search and Rescue engineering case study.

The generated responses were compared based on Reasoning, Correctness, and Token Usage, demonstrating the effectiveness of different prompting strategies in solving technical problems and generating meaningful AI-based outputs.
