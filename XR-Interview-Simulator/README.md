# XR Interview Simulator

**Practise a job interview in WebXR.** You walk into a meeting room at a fictional company, meet an animated interviewer, answer six questions, get a coaching note on every answer and finish with a performance report.

**Start the interview:** `https://lindiwed-collab.github.io/AR-VR-Portfolio/XR-Interview-Simulator/`

Plays on a laptop, on a phone, or in a VR headset. No install, no account.

![XR Interview Simulator](screenshots/03-question.png)

> Nova Analytics and the interviewer, Ms Mokoena, are fictional. Real interviews vary, so use this to build good habits rather than to predict an outcome.

## How it works

You are interviewing for a **Junior Business Analyst** role. The interviewer asks six questions, one at a time:

1. Tell me about yourself
2. Why should we hire you?
3. Tell me about a time you solved a difficult problem
4. A stakeholder asks you to "make the dashboard better". What do you do?
5. Sales dropped 15% last month. How would you start analysing it?
6. Do you have any questions for us?

For each question you choose one of three answers. Each is rated **Strong**, **Okay** or **Weak**, the interviewer reacts (a smile and a nod, or a frown and a head shake), and a **coach's note** explains why.

## The performance report

Every answer scores points on the skills it shows. The report shows percentages for **communication**, **confidence**, **technical knowledge** and **problem solving**, an **overall** score and one of three recommendations: *Ready for interview*, *Almost there* or *Keep practising*. It also names your strongest area and gives a coaching tip for the one to practise next.

## Controls

| Device | Look | Choose an answer |
| --- | --- | --- |
| Laptop or desktop | Drag the mouse | Click |
| Phone or tablet | Drag, or move the phone | Tap |
| VR headset | Turn your head | Controller trigger |

The interviewer's voice uses your browser's built-in speech. Turn it off with the **Voice** button.

## Screenshots

| | |
| --- | --- |
| ![Room](screenshots/02-room.png) | ![Feedback](screenshots/04-feedback.png) |
| ![Report](screenshots/05-report.png) | |

## What it demonstrates

- **Employability and learning design:** realistic questions, rated answers and specific coaching, not just a score
- **Character design in XR:** an interviewer with expressions, lip movement, nods and head shakes, built from simple shapes and a canvas face
- **Spatial UI:** answer cards laid out at table height and a speech bubble above the interviewer, drawn to canvas so text stays sharp
- **Scoring model:** four skill dimensions scored across six questions
- **Room to grow:** the answers are fixed options today, so the same structure could be connected to speech input and an AI evaluator later

## Built with

- [A-Frame](https://aframe.io) 1.7.0 (MIT licence), bundled in `assets/aframe.min.js`
- WebXR, JavaScript, HTML Canvas, the Web Audio API and the Web Speech API
- No image, model or sound files: the room, the people and every sound are generated in code

## Edit the questions

All questions, answers, ratings and coaching notes live in the `QUESTIONS` list near the top of the script in `index.html`. Each answer has a rating (`strong`, `okay` or `weak`), points for the skills it shows, and a coaching note. Add your own questions for any role.

## Author

Lindiwe Dlomo, Johannesburg, South Africa
[LinkedIn](https://linkedin.com/in/lindiwedlomo-b50050b8) | [GitHub](https://github.com/LindiweD-Collab)
