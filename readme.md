
OpsFlow: AI Invoice Review for Aurelia Trust

A UI/UX case study for an AI-assisted invoice review tool at a fictional bank. The AI reads each invoice and a finance manager steps in only when the AI is unsure.

🔗 **Figma prototype:** [PASTE FIGMA LINK]

> Aurelia Trust is a fictional bank made for this project. Photos are free-to-use placeholders.

## Problem
Finance teams spend hours checking invoices by hand. Most are fine, but a few have errors that are easy to miss.

## Goal
Help managers spend their time only on risky invoices, and make it clear when the AI is unsure.

## Process
1. **Wireframes:** gray layouts for the queue, the review screen, and the error state
2. **UI design:** a purple and gold theme in night and day modes
3. **Design system:** colors, text styles, buttons, cards, and status pills
4. **Prototype:** a clickable flow in Figma
5. **Working app:** a coded version with real editing and approving
## Screens

### Wireframes
![Triage wireframe](wf1.png)
![Review wireframe](wf2.png)
![Error wireframe](wf3.png)

### Triage queue
![Triage night](Triage-Night.png)
![Triage day](Triage-day.png)

### Triage after approval
![Triage approved](Triage-approved.png)

### AI review (split screen)
![AI review](Ai-review.png)

### Edit mode
![Edit mode](edit-mode.png)

### Low-confidence error state
![Edit mode blurry](edit-mode-blurry.png)
![Re-upload prompt](reupload.png)

### Re-upload flow
![Re-uploaded](re-uploaded.png)

### Saved
![Saved](Saved.png)

### Design system
![Design system](design-system.png)

## Key Design Decisions
- *Confidence bars and pills:* managers see at a glance which invoices need attention (green, orange, red).
- *One gold button per screen:* Approve is always the clear main action.
- *Error state designed on purpose:* a blurry receipt shows a warning, and the user can re-upload or enter the fields manually.
- *Night and day modes:* a dark default with a light version for bright offices.

## Challenges and Fixes
- Hidden text behind shapes, fixed by correcting layer order
- Day mode colors, recolored with Selection colors
- Figma can’t type into fields, so editing is shown with extra screens and fully working in the live app

## What I Learned
Wireframing before styling, building a color system, designing for AI uncertainty, prototyping flows, and turning a design into working code.

## Tools
Figma 

## Author
[Ankit Nishad] · [LINKEDIN OR BEHANCE LINK]
