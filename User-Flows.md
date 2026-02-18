# 5. User Flows

This section visualizes the interaction logic for the core features of NexTime. We focus on the journey from individual setup to group coordination and automated task management.

---

## 5.1 Flow 1: Authentication & Personal schedule integration

This flow handles how a user enters the system and establishes their availability data—the foundation for all group synchronization features.

**Step-by-step Interaction:**
1. **Initial entry:** The user opens the app. The system checks for an existing session.
2. **Authentication:** If it is the first time on a new device, the user is directed to the login/signup page (via Gmail or Phone).
3. **Landing on main UI:** After successfully logging in, users will enter the main chat screen, which displays the chat list (friends or groups - by default, it shows a list of friends, and users can change the default settings and switch between the two lists on the main screen), the friend search bar, the group creation feature, and the Floating Bar below.
4. **Accessing settings:** The user taps the floating bar to enter Personal Settings.
5. **Profile setup:** The user selects "Profile settings and privacy option" to configure user profile and toggle options.
6. **Weekly setup:** The user selects "Weekly schedule" to configure recurring busy slots (e.g., school/work hours) on a 7-day heatmap.
7. **Monthly setup:** The user selects "Monthly events" to view a calendar. By tapping the [+] icon, they add specific one-time events using a 1-day heatmap for precise timing.

> **Link drive for the first user flow:** https://drive.google.com/file/d/1UHIhmplDnWNe8lKxRgcH1-SdBus8NTAy/view?usp=sharing.
![Flow 1 - Auth & Schedule Integration](
<img width="1403" height="691" alt="Authentication PersonalScheduleIntegration drawio" src="https://github.com/user-attachments/assets/3cc70682-246d-436e-aeb0-54d08cf789f6" />
)

---

## 5.2 Flow 2: Group schedule overlay & Voting

This flow demonstrates the core value proposition: identifying common free time within a group and finalizing a meeting slot.

**Step-by-step Interaction:**
1. **Trigger:** Inside a group chat, any member taps the group calendar icon.
2. **Data processing:** The system fetches availability data from all members and processes the intersections.
3. **Visualization:** A group schedule heatmap is displayed, showing "busy" vs. "free" density for each hour of that day.
4. **Decision point:** The user analyzes the heatmap and decides to propose a meeting.
5. **Action:** The user long-presses a specific time slot to trigger the poll creation interface.
6. **Finalization:** The user sets the title and multiple options based on the heatmap data and publishes the voting card to the chat thread.

> **Link drive for the second user flow:** https://drive.google.com/file/d/1GSOtG9M1aJGndUeLV45vh--CoQ20bFIu/view?usp=sharing.
![Flow 2 - Group Overlay & Voting](
<img width="799" height="751" alt="_GroupScheduleOverlay Voting drawio" src="https://github.com/user-attachments/assets/2403c063-b120-4d9b-b2cb-cd22a24aa01d" />
)

---

## 5.3 Flow 3: Prompt-to-checklist automation

This flow shows how NexTime uses natural language processing to turn simple chat messages into actionable, interactive checklists.

**Step-by-step Interaction:**
1. **Communication:** In the chat window, a user types a command prompt following the standard format (e.g., Date "Title" Amount Names).
2. **Processing:** The NLP Engine parses the string to extract key entities (Date, Task Title, Financial Data, and Assignees).
3. **Validation:** If the pattern is correct, the system displays a preview checklist card to the sender.
4. **Correction:** If the pattern is unrecognized, the system provides a helpful "Error hint" with the correct syntax.
5. **Posting:** The user reviews the preview and confirms the post.
6. **Execution:** An interactive checklist card is published to the group, allowing everyone to track progress in real-time.

> **Link drive for the thirst user flow:** https://drive.google.com/file/d/1j-39Nih-K5wHdXNb2FLBbTxaQuXkZN5u/view?usp=sharing.
![Flow 3 - Prompt Automation](
<img width="869" height="531" alt="PrompttoChecklistAutomation drawio" src="https://github.com/user-attachments/assets/866ba1ff-27a6-4cd7-b3b7-3526425c679b" />
)