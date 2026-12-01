# Ex.No.5 – Engineering Problem Solving Using Prompt Chaining

**NAME:** KAVIRAJ P

**Register No.:** 212225230135

## Aim

To solve an engineering problem using multiple AI prompts through prompt chaining and understand how AI tools help in problem identification, requirement analysis, system architecture, algorithm development, flowchart creation, coding, testing, and documentation.

## AI Tools Required

1. ChatGPT
2. Google Gemini
3. Claude AI
4. Python IDLE / Google Colab
5. Draw.io (Flowchart Design)

## Explanation

Prompt chaining is a technique in which multiple prompts are connected step by step to solve a complex problem. The output of one prompt is used as the input for the next prompt.

In this experiment, an AI-based Smart Traffic Management System is selected as the engineering problem. The system aims to reduce traffic congestion by analyzing vehicle density and adjusting traffic signal timings.

## 1. Problem Identification

**Problem:** Traffic congestion is a major problem in cities. Fixed traffic signal timings cause unnecessary waiting time and traffic delays.

**Proposed Solution:** Develop an AI-based Smart Traffic Management System that adjusts traffic signal timings based on vehicle density.

## 2. Requirement Analysis

**Functional Requirements:**
- Detect vehicles on roads.
- Calculate vehicle density.
- Adjust traffic signal timings.
- Give priority to roads with higher traffic density.
- Display traffic signal status.

**Non-Functional Requirements:**
- Fast processing.
- Accuracy in vehicle detection.
- User-friendly interface.
- Reliable performance.

**Prompt 1:**

Act as a system analyst. Analyze the problem of urban traffic congestion and identify the functional and non-functional requirements for an AI-based Smart Traffic Management System.

## 3. System Architecture

The system consists of the following components:

1. Camera Input – Captures road traffic images.
2. Vehicle Detection – Identifies vehicles using AI.
3. Density Calculation – Calculates the number of vehicles.
4. Signal Controller – Adjusts signal timing based on traffic density.
5. Output Display – Displays the traffic signal status.

**Prompt 2:**

Act as a software architect. Design a system architecture for an AI-based Smart Traffic Management System. Explain each module and its functionality.

## 4. Algorithm

1. Start the system.
2. Capture traffic images from all roads.
3. Detect vehicles in each image.
4. Calculate vehicle density.
5. Compare the density of all roads.
6. Select the road with the highest traffic density.
7. Assign green signal to the selected road.
8. Display the signal status.
9. Repeat the process.

**Prompt 3:**

Act as an algorithm designer. Generate a step-by-step algorithm for an AI-based Smart Traffic Management System based on vehicle density.

## 5. Flowchart

```text
       START
         |
         v
 Capture Traffic Images
         |
         v
 Detect Vehicles
         |
         v
 Calculate Vehicle Density
         |
         v
 Compare Road Densities
         |
         v
 Select Highest Density Road
         |
         v
 Assign Green Signal
         |
         v
 Display Signal Status
         |
         v
   Repeat Process
```

**Prompt 4:**

Generate a simple flowchart for an AI-based Smart Traffic Management System showing vehicle detection, density calculation, road selection, and signal control.

## 6. Python Code

**Prompt 5:**

Act as a Python programmer. Develop a simple AI-based Smart Traffic Management System using Python. Accept vehicle counts from four roads, identify the road with the highest vehicle density, and assign a green signal to that road.

**Python Program:**

```python
roads = {}

for i in range(1, 5):
    count = int(input(f"Enter vehicle count for Road {i}: "))
    roads[f"Road {i}"] = count

selected_road = max(roads, key=roads.get)

print("\nTraffic Signal Status")

for road, count in roads.items():
    if road == selected_road:
        print(road, "- GREEN SIGNAL")
    else:
        print(road, "- RED SIGNAL")

print("\nHighest Traffic Density:", selected_road)
```

## 7. Sample Output

```text
Enter vehicle count for Road 1: 25
Enter vehicle count for Road 2: 40
Enter vehicle count for Road 3: 15
Enter vehicle count for Road 4: 30

Traffic Signal Status

Road 1 - RED SIGNAL
Road 2 - GREEN SIGNAL
Road 3 - RED SIGNAL
Road 4 - RED SIGNAL

Highest Traffic Density: Road 2
```

## 8. Testing

The system is tested with different vehicle counts to verify its functionality.

| Test Case | Road 1 | Road 2 | Road 3 | Road 4 | Expected Green Signal |
|---|---:|---:|---:|---:|---|
| 1 | 25 | 40 | 15 | 30 | Road 2 |
| 2 | 50 | 20 | 10 | 15 | Road 1 |
| 3 | 10 | 15 | 60 | 25 | Road 3 |
| 4 | 20 | 30 | 25 | 70 | Road 4 |

**Prompt 6:**

Act as a software tester. Generate test cases for the Smart Traffic Management System and verify whether the system correctly selects the road with the highest vehicle density.

## 9. Documentation

The AI-based Smart Traffic Management System is designed to reduce traffic congestion by selecting roads based on vehicle density. It uses vehicle count information to determine which road should receive the green signal.

The proposed system demonstrates how AI-assisted prompt chaining can help in developing an engineering solution from problem identification to implementation and testing.

**Prompt 7:**

Act as a technical documentation writer. Prepare project documentation for the AI-based Smart Traffic Management System, including its objective, requirements, architecture, algorithm, implementation, testing, and conclusion.

## 10. Prompt Chaining Process

The following sequence explains the prompt chaining process:

```text
Problem Identification
          |
          v
Requirement Analysis
          |
          v
System Architecture
          |
          v
Algorithm Design
          |
          v
Flowchart Creation
          |
          v
Python Code Generation
          |
          v
Testing and Validation
          |
          v
Documentation
```

## 11. Advantages of Prompt Chaining

1. Breaks complex problems into smaller tasks.
2. Improves the quality of AI-generated outputs.
3. Reduces development time.
4. Helps in systematic problem-solving.
5. Improves code generation and testing.
6. Makes project documentation easier.

## Conclusion

Prompt chaining is an effective AI technique for solving complex engineering problems through a sequence of connected prompts. In this experiment, an AI-based Smart Traffic Management System was designed using multiple prompts covering problem identification, requirement analysis, architecture, algorithm, flowchart, Python coding, testing, and documentation.

## Result

The corresponding prompts were executed successfully. An AI-based Smart Traffic Management System was designed and implemented using the prompt chaining technique.
