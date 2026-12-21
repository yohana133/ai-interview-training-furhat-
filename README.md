# Job Interview Training with Embodied AI (Furhat + LLM)

An interview-training setup in which the **Furhat social robot** is connected to a **large language model** and acts as a job interviewer that gives spoken feedback. It was compared with a **text-based chatbot** that uses the same model.

*Group project (4 students) for the course Human-Computer Interaction, Vrije Universiteit Amsterdam, 2025.*

## Goal
Recent graduates often lack confidence and experience in corporate job interviews. This project investigates whether practising with an embodied AI agent, which speaks and uses facial expressions, prepares people better than practising with a text-based chatbot.

**Research question:** Does training with a verbal and expressive AI model improve perceived self-confidence and preparedness for a job interview more than a text-based chatbot?

## How it was built
1. **LLM integration:** both systems use the same reasoning model (Qwen QwQ-32B) through the **Groq API**. System prompts assign the model the role of interviewer, preload five interview questions and define how to give short feedback after each answer.
2. **Furhat skill:** a custom Furhat skill (Kotlin) sends the participant's spoken answer to the model and lets the robot speak the generated feedback. Timing was tuned for a natural conversation: a 40-second thinking window, a 3-second pause before sending, and a maximum answer time of 60 seconds.
3. **Chatbot:** the same prompts were used in the Groq Playground as a text-based chat interface.

## User study
- **Design:** within-subject study with 8 participants (recent or soon-to-be graduates), each doing a 10-minute session with both systems
- **Counterbalancing:** order and question sets (A and B) were rotated to reduce learning and order effects
- **Measures:** pre- and post-task questionnaires on confidence, usefulness, realism and preference, analysed with paired t-tests

## Results
- Furhat was rated as **significantly more useful** than the chatbot (4.6 vs 3.2 on a 5-point scale, p = 0.028).
- Confidence rose after training with Furhat (2.6 → 3.6), but this increase was not statistically significant. After the chatbot session, confidence did not change.
- Most participants preferred Furhat and would recommend it to others.

📄 [Read the full report](Team%20%5B19%5D%20-%20Final%20Report.pdf)

## Tools
Furhat robot · Kotlin · Groq API · Qwen QwQ-32B · Prompt design · User study · Paired t-tests

## Team
This project was developed as a group assignment by Yasmina Assarrar, Souraya Benhamou, Jad Charafeddine and Yohana Zemlay.

**My contribution:** I managed the setup and guidance of the user study, including preparing the Furhat robot and the chatbot and guiding participants through the sessions. 
