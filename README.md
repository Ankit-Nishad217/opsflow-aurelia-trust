# OpsFlow: AI Invoice Review for Aurelia Trust

A UI/UX case study for an AI-assisted invoice review tool at a fictional bank. The AI reads each invoice and a finance manager steps in only when the AI is unsure.

🔗 **Figma prototype:** [https://www.figma.com/proto/U21yhySBDT0Vu2kn7S4ch3/Untitled?node-id=14-27&viewport=215%2C92%2C0.08&t=hT00eHNGZCuVlGt2-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=14%3A27&page-id=13%3A2]
🔗 **Live working app:** https://claude.ai/artifact/GiDyPanXaPxuGf3DA5KQJ9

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
![Triage wireframe](screenshots/wf1.png)
![Review wireframe](screenshots/wf2.png)
![Error wireframe](screenshots/wf3.png)

### Triage queue
![Triage night](screenshots/triage-night.png)
![Triage day](screenshots/triage-day.png)

### AI review (split screen)
![AI review](screenshots/ai-review.png)

### Low-confidence error state
![Low confidence](screenshots/low-confidence.png)

### Design system
![Design system](screenshots/design-system.png)

## Key Design Decisions
- **Confidence bars and pills:** managers see at a glance which invoices need attention (green, orange, red).
- **One gold button per screen:** Approve is always the clear main action.
- **Error state designed on purpose:** a blurry receipt shows a warning, and the user can re-upload or enter the fields manually.
- **Night and day modes:** a dark default with a light version for bright offices.

## Challenges and Fixes
- Hidden text behind shapes, fixed by correcting layer order
- Day mode colors, recolored with Selection colors
- Figma can’t type into fields, so editing is shown with extra screens and fully working in the live app

## What I Learned
Wireframing before styling, building a color system, designing for AI uncertainty, prototyping flows, and turning a design into working code.

## Tools
Figma · HTML, CSS, JavaScript

## Author
[Ankit Nishad] · [LINKEDIN OR BEHANCE LINK]
