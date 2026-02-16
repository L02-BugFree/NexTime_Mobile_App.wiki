# 4. MVP Features & Prioritization

The Minimum Viable Product (MVP) for NexTime focuses on solving the two most critical pain points: identifying common free time and automating post-event accountability.

## 4.1 MVP Feature List & Justification:

| Feature | Description | Why it is Critical? |
| :--- | :--- | :--- |
| **User Authentication & Profiles** | Basic sign-up/login and personal profile management. | Fundamental for security and individual schedule management. |
| **Personal Schedule Management** | Users can set recurring weekly busy slots and specific monthly events. | Provides the source data for the group synchronization algorithm. |
| **Group Chat & Management** | Basic text messaging and group creation/member invitation. | The communication hub where coordination happens. |
| **Visual Schedule Overlay (Heatmap)** | A view that overlaps all members' schedules to show "Busy" vs. "Free" slots. | The core USP. Eliminates manual "Who is free?" questions. |
| **Group Voting System** | Create polls for specific time slots directly linked to the Heatmap. | Bridges the gap between "seeing free time" and "deciding on a slot." |
| **Prompt-based Checklist** | Automated generation of payment/task checklists via specific text patterns. | Solves the accountability problem immediately after an event. |

---

## 4.2 Impact-Effort Matrix:

To prioritize development, we categorize these features into a 2x2 matrix based on their Impact (Value to user) and Effort (Development complexity).

| | **Low Effort** | **High Effort** |
| :--- | :--- | :--- |
| **High Impact** | **Quick Wins:** <br> - Basic Group Chat <br> - Schedule Overlay (Core logic) <br> - Manual Checklist | **Major Projects (The Core):** <br> - Advanced Heatmap UI <br> - Prompt-to-Checklist Engine (NLP) |
| **Low Impact** | **Fill-ins:** <br> - User Profile customization <br> - Simple Emojis in Chat | **Thankless Tasks:** <br> - Advanced Chat features (Voice/Video) <br> - Third-party Calendar Sync (Google/iCloud) |

---

## 4.3 MVP Justification: (Why these features for the first release?)

The selected MVP features are prioritized based on the High Impact quadrants:

* **Efficiency (Schedule Overlay):** This is our primary differentiator. We prioritize the core logic of finding free time intersections to provide immediate value that Zalo/Messenger lacks.
* **Accountability (Automated Checklist):** This feature ensures user retention. By automating the most "annoying" part of a meeting (collecting money or assigning tasks), we create a high-value experience.
* **Simplicity:** We deliberately exclude advanced chat features (voice, video, stickers) to focus our 90-day development cycle on the unique scheduling algorithm and prompt recognition engine.