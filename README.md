# EX.NO.7 – Development of a Prompt-Based Personal Productivity Assistant

**Date:** 07-12-2026

**Register Number:** 212224060256

## AIM

To develop a prompt-based application using ChatGPT to organize daily tasks, manage schedules, generate reminder plans, suggest wellness tips and adapt to user preferences using basic, intermediate and advanced prompt designs.

## AI TOOLS REQUIRED

- ChatGPT

## EXPLANATION

A personal productivity assistant uses a Large Language Model (LLM) to understand natural language instructions and generate personalized responses. The proposed application helps college students manage assignments, examination preparation, project work, placement training and personal activities.

## PROBLEM STATEMENT

### AI-Based Personal Productivity Assistant for College Students

College students face difficulties in managing academic schedules, assignment deadlines, project activities and personal responsibilities. The proposed assistant organizes daily activities, prioritizes important tasks, detects scheduling conflicts and provides personalized productivity and wellness suggestions.

## OBJECTIVES

- Manage daily academic and personal tasks.
- Generate personalized study schedules.
- Prioritize tasks based on deadlines.
- Identify overlapping appointments.
- Provide wellness tips and reminder plans.
- Adapt responses based on user feedback.

## PROCEDURE

1. Define the requirements of the personal productivity assistant.
2. Design a basic prompt for daily task management.
3. Upgrade the prompt by adding user preferences and constraints.
4. Develop an advanced prompt using the persona pattern.
5. Simulate user interaction through ChatGPT.
6. Collect user feedback and modify the schedule.
7. Compare the outputs of different prompt designs.
8. Evaluate the effectiveness of the application.

## IMPLEMENTATION OF PROMPTING TECHNIQUES

### Stage 1 – Basic Prompting

**Prompt:**

> Create a daily timetable for a college student.

**Sample ChatGPT Output:**

| Time | Activity |
| --- | --- |
| 6:00 AM | Wake up |
| 7:00 AM | Study |
| 8:00 AM | Breakfast |
| 9:00 AM – 4:00 PM | College |
| 5:00 PM | Relaxation |
| 6:00 PM | Complete assignments |
| 8:00 PM | Dinner |
| 9:00 PM | Revision |
| 10:30 PM | Sleep |

**Observation:** The timetable is general and does not consider individual preferences, academic priorities or specific deadlines.

### Stage 2 – Intermediate Prompting

**Prompt:**

> Create a personalized daily timetable for an ECE college student attending college from 8 AM to 4 PM. Include Java programming, RFID project development, assignment completion, aptitude preparation and relaxation time.

**Sample ChatGPT Output:**

| Time | Activity |
| --- | --- |
| 6:00 AM – 6:30 AM | Exercise |
| 6:30 AM – 7:00 AM | Aptitude preparation |
| 7:00 AM – 8:00 AM | Breakfast and preparation |
| 8:00 AM – 4:00 PM | College |
| 4:00 PM – 5:00 PM | Travel and relaxation |
| 5:00 PM – 6:00 PM | Java programming |
| 6:00 PM – 7:00 PM | RFID project development |
| 7:00 PM – 8:00 PM | Assignment completion |
| 8:00 PM – 9:00 PM | Dinner and relaxation |
| 9:00 PM – 10:00 PM | Subject revision |
| 10:30 PM | Sleep |

**Observation:** The intermediate prompt generates a more personalized response based on academic requirements and student interests.

### Stage 3 – Advanced Prompting (Persona Pattern)

**Prompt:**

> Act as my personal AI productivity assistant for college studies and placement preparation. Organize my daily academic and personal tasks, prioritize them based on urgency and deadlines, and create personalized study timetables. Allocate time for Java programming, aptitude preparation and engineering projects. Identify overlapping schedules and suggest alternative time slots. Provide daily wellness tips, track completed and pending tasks within this conversation, and adapt the timetable based on my feedback. Answer general academic and productivity-related queries. Present the output using a structured timetable, priority list, task status and daily summary. Use simple English and practical suggestions. Ask for missing essential information when needed. Do not claim to send notifications unless a reminder service is connected.

**Sample ChatGPT Output – Personal Productivity Assistant Dashboard:**

| Time | Task | Priority | Status |
| --- | --- | --- | --- |
| 5:00 PM – 6:00 PM | Complete MEMS assignment | High | Pending |
| 6:00 PM – 7:00 PM | Practice Java programming | High | Pending |
| 7:00 PM – 8:00 PM | RFID project development | Medium | Pending |
| 8:00 PM – 8:30 PM | Dinner | Personal | Planned |
| 8:30 PM – 9:00 PM | Aptitude preparation | Medium | Pending |
| 9:00 PM – 9:30 PM | Revise communication systems | Medium | Pending |
| 9:30 PM – 10:00 PM | Exercise and relaxation | Low | Pending |

**Daily Summary:** 6 tracked tasks, 0 completed, 6 pending. Dinner is a scheduled break and is not counted as a tracked task.

**Wellness Tip:** Take regular screen breaks, drink sufficient water and maintain a consistent sleep schedule.

**Observation:** Advanced prompting produces structured, prioritized and adaptable responses.

## FEATURES OF THE APPLICATION

### 1. Daily Task Manager

**User Prompt:**

> Add Java practice, MEMS assignment and RFID project work to my daily tasks. Prioritize the MEMS assignment because the submission deadline is tomorrow.

**Sample AI Output:**

| Task | Priority | Duration |
| --- | --- | --- |
| MEMS assignment | High | 1 hour |
| Java practice | Medium | 1 hour |
| RFID project work | Medium | 1 hour |

### 2. Smart Scheduler

**User Prompt:**

> Schedule Java practice at 6 PM and a project team meeting at 6 PM. Allocate one hour to each activity.

**Sample AI Output:**

Scheduling conflict detected. Both activities are scheduled at the same time. Suggested updated schedule:

| Time | Activity |
| --- | --- |
| 6:00 PM – 7:00 PM | Project team meeting |
| 7:00 PM – 8:00 PM | Java practice |

### 3. Reminder Generator

**User Prompt:**

> Remind me to submit my MEMS assignment at 9 AM tomorrow.

**Sample AI Output:**

- Task: Submit MEMS assignment.
- Time: Tomorrow at 9:00 AM.
- Priority: High.
- Status: Reminder plan generated. No actual notification is scheduled in this prototype.

### 4. Wellness Tips Generator

**User Prompt:**

> Suggest wellness tips for a student who spends several hours studying and programming.

**Sample AI Output:**

- Drink sufficient water throughout the day.
- Follow the 20-20-20 rule for screen breaks.
- Perform regular physical exercise.
- Maintain a consistent sleep schedule.
- Take short breaks between study sessions.

### 5. User Preference Adaptation

**User Prompt:**

> I prefer learning Java in the morning instead of the evening. Modify my timetable.

**Sample AI Output:**

| Time | Updated Activity |
| --- | --- |
| 6:00 AM – 7:00 AM | Java programming |
| 7:00 AM – 8:00 AM | Breakfast and preparation |
| 8:00 AM – 4:00 PM | College |
| 4:00 PM – 5:00 PM | Travel and relaxation |
| 5:00 PM – 6:00 PM | Assignment completion |
| 6:00 PM – 7:00 PM | RFID project work |
| 7:00 PM – 8:00 PM | Aptitude preparation |
| 8:00 PM – 9:00 PM | Dinner and relaxation |
| 9:00 PM – 10:00 PM | Subject revision |
| 10:30 PM | Sleep |

The assistant adapts its schedule according to the user's updated preferences within the conversation.

### 6. General Queries

**User Prompt:**

> How can I prepare for placement interviews while managing college assignments?

**Sample AI Output:**

Reserve one hour daily for programming and aptitude practice, prioritize assignments by deadline, revise technical subjects regularly and practice mock interviews during weekends.


## COMPARISON OF PROMPTING TECHNIQUES

| Parameter | Basic Prompt | Intermediate Prompt | Advanced Prompt |
| --- | --- | --- | --- |
| Personalization | Low | Medium | High |
| Accuracy | Moderate | Good | Good |
| Task management | Basic | Structured | Detailed |
| Priority management | Not requested | Limited | Included |
| Conflict detection | Not requested | Limited | Included |
| User adaptation | Not requested | Limited | Included |
| Output quality | General | Improved | Comprehensive |
| User experience | Basic | Good | Interactive |

## PERFORMANCE EVALUATION

Each criterion is scored out of 5. The following is an illustrative rubric-based evaluation of the sample outputs, not an independently measured benchmark.

| Evaluation Criteria | Basic | Intermediate | Advanced |
| --- | ---: | ---: | ---: |
| Accuracy | 3 | 4 | 5 |
| Personalization | 2 | 4 | 5 |
| Creativity | 2 | 4 | 5 |
| Clarity | 3 | 4 | 5 |
| User experience | 3 | 4 | 5 |
| **Total** | **13/25** | **20/25** | **25/25** |
| **Percentage** | **52%** | **80%** | **100%** |

## ADVANTAGES

- Improves daily task organization and time management.
- Reduces manual planning effort.
- Provides personalized recommendations.
- Helps students manage academic deadlines.
- Supports natural language interaction.
- Adapts to changing user requirements.


## CONCLUSION

The prompt-based personal productivity assistant demonstrates how Large Language Models can be utilized to solve everyday problems. The progression from basic to advanced prompting improves personalization, task organization and response quality. The application helps students manage academic activities, improve time management and maintain a balanced lifestyle.

## RESULT

Thus, a prompt-based personal productivity assistant prototype was demonstrated using ChatGPT. Different prompt designs and sample outputs were analyzed to understand personalization, creativity, task management and practical problem-solving capabilities. The prototype supports conversational planning and preference adaptation; real notifications and persistent storage require further implementation.
