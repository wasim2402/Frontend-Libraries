# Frontend UI Libraries & Resources

A personal reference list of UI libraries, design systems, animation libraries, smooth-scrolling tools, and frontend resources for building modern, polished web applications.

These resources are mainly useful for **UI inspiration, components, AI interfaces, animations, interactions, and smooth scrolling**.

> **Note:** These are not necessarily dependencies to install. Some are used as design/code references, while others such as GSAP and Lenis are actual frontend libraries that can be installed when needed.

---

## 1. Taste Skill

**Website:** https://www.tasteskill.dev/  
**GitHub:** https://github.com/Leonxlnx/taste-skill

### Best For

- Improving frontend design quality
- Premium UI direction
- AI-generated frontend development
- Avoiding generic AI-looking interfaces
- Layout and visual hierarchy
- Typography and spacing
- Animation and interaction ideas
- Redesigning existing interfaces

### Use When

You want an AI coding agent such as Claude or Cursor to produce a more thoughtful and polished frontend instead of a generic SaaS layout.

---

## 2. OpenUI

**Website:** https://openui.com/  
**GitHub:** https://github.com/thesysdev/openui

### Best For

**Generative UI and AI-native interfaces.**

Useful for:

- AI chat interfaces
- Generative UI
- Dynamic components
- AI responses
- Interactive AI experiences
- Dynamic forms
- Agent interfaces
- Streaming UI
- AI-generated layouts

### Good For

- AI agents
- Chatbots
- AI assistants
- AI dashboards
- Agentic workflows
- Dynamic AI responses

---

## 3. BoardUI

**Website:** https://boardui.com/  
**GitHub:** https://github.com/BoardUI/boardui

### Best For

**Agentic and AI-product interfaces.**

Useful UI patterns include:

- AI chat
- Agent thinking states
- Agent logs
- Composer
- Task lists
- Dashboards
- Data tables
- Notifications
- Sidebars
- Search interfaces
- Progress states
- AI workflow interfaces

### Particularly Useful

```text
AI Chat
AI Thinking
Agent Activity
Task Management
AI Actions
Dashboard
Data Table
Notifications
```

---

## 4. Kobra Systems

**Button Components:** https://kobra.systems/components/button

### Best For

Button and interaction design.

Useful for:

- Primary buttons
- Secondary buttons
- Ghost buttons
- Icon buttons
- Hover states
- Active states
- Loading states
- Button animations
- CTA design

---

## 5. Beam

**Website:** https://libraries.dev/beam

### Best For

Modern visual effects and AI-oriented components.

Useful for:

- AI components
- Animated borders
- Gradient borders
- Glow effects
- Interactive elements
- Premium cards
- AI states
- Visual feedback

### Good For

```text
AI Interface
     ↓
Visual Feedback
     ↓
Animated Border
     ↓
Subtle Motion
     ↓
Premium Interaction
```

---

## 6. Aceternity UI

**Website:** https://ui.aceternity.com/  
**GitHub:** https://github.com/aceternity-ui/ui

### Best For

Modern React + Tailwind components and animations.

Particularly useful for:

- Landing pages
- Hero sections
- Animated backgrounds
- Text animations
- Cards
- Hover effects
- Spotlight effects
- Scroll animations
- Interactive sections
- Product showcases
- Premium visual effects

### Common Use Cases

```text
Landing Page
├── Hero
├── Animated Text
├── Feature Section
├── Interactive Cards
├── Scroll Effects
└── CTA
```

---

## 7. GSAP

**Website:** https://gsap.com/  
**GitHub:** https://github.com/greensock/GSAP

### Best For

**Advanced, high-performance web animations.**

GSAP (GreenSock Animation Platform) is useful when CSS transitions or basic animation libraries aren't enough.

### Useful For

- Complex animations
- Timeline-based animations
- Scroll-driven animations
- Page transitions
- Element transformations
- SVG animations
- Text animations
- Sequenced animations
- Interactive UI
- Parallax effects
- Advanced micro-interactions
- Motion-controlled interfaces

### Important GSAP Concepts

```text
Tween
→ Animate an element

Timeline
→ Sequence multiple animations

ScrollTrigger
→ Connect animations to scrolling

SplitText
→ Animate text character/word/line by line

Flip
→ Animate layout/state changes
```

### Use GSAP When

You need **precise control over motion** rather than simple hover/fade effects.

For simple interactions, prefer CSS animations or lightweight solutions.

---

## 8. Lenis

**Website:** https://lenis.darkroom.engineering/  
**GitHub:** https://github.com/darkroomengineering/lenis

### Best For

**Smooth scrolling and scroll interaction.**

Lenis provides smooth, customizable scrolling for modern websites.

### Useful For

- Smooth page scrolling
- Landing pages
- Portfolio websites
- Creative websites
- Scroll-based interactions
- Scroll animations
- Smooth scrolling with GSAP
- Premium scrolling experiences

### Particularly Useful With

```text
Lenis
   +
GSAP
   +
ScrollTrigger
```

This combination can be useful for highly interactive landing pages and portfolio experiences.

### Typical Architecture

```text
User Scroll
     ↓
Lenis
     ↓
Smooth Scroll
     ↓
GSAP ScrollTrigger
     ↓
Animated UI
```

### Important

Don't automatically add smooth scrolling to every application.

It can be valuable for:

- Portfolios
- Creative websites
- Marketing websites
- Product landing pages

For normal dashboards and application interfaces, native scrolling may provide a better experience.

---

# Quick Comparison

| Resource | Primary Focus | Best Use |
|---|---|---|
| **Taste Skill** | Design quality | Overall frontend design |
| **OpenUI** | Generative UI | AI-generated interfaces |
| **BoardUI** | Agentic UI | AI agents and workflows |
| **Kobra Systems** | Buttons | Button/interaction design |
| **Beam** | AI + visual effects | Borders, AI components, effects |
| **Aceternity UI** | UI + animation | Landing pages and interactive UI |
| **GSAP** | Advanced animation | Complex motion and scroll animations |
| **Lenis** | Smooth scrolling | Premium scroll experiences |

---

# Recommended Usage

### General UI

**Taste Skill**

Use for overall design quality and visual direction.

### AI Projects

**OpenUI + BoardUI**

Use for:

- AI chat
- Agent interfaces
- Generative UI
- AI actions
- Thinking states
- Dynamic responses

### Individual Components

**Kobra + Beam**

Use for:

- Buttons
- Borders
- AI states
- Micro-interactions
- Visual effects

### Landing Pages

**Aceternity UI**

Use for:

- Hero sections
- Interactive sections
- Visual storytelling
- Premium effects

### Advanced Animation

**GSAP**

Use when you need:

- Complex timelines
- Scroll-triggered animation
- Sequenced motion
- Precise animation control
- Advanced interactions

### Smooth Scrolling

**Lenis**

Use for:

- Portfolio websites
- Creative websites
- Landing pages
- Scroll-heavy experiences

---

# GSAP + Lenis

For highly animated websites, a useful combination is:

```text
Lenis
  ↓
Smooth Scroll
  ↓
GSAP
  ↓
ScrollTrigger
  ↓
Interactive Animations
```

Example:

```text
Scroll down
    ↓
Lenis controls smooth scrolling
    ↓
ScrollTrigger detects scroll position
    ↓
GSAP animates elements
    ↓
Hero / text / cards / images respond to scroll
```

This is particularly useful for **portfolio and creative frontend projects**.

---

# Personal UI Development Rule

Use these resources as a **reference library**, not as a collection of unrelated design systems.

```text
Reference
   ↓
Understand the pattern
   ↓
Adapt to the project
   ↓
Use your own components
   ↓
Keep the UI consistent
```

Avoid blindly combining multiple visual systems.

Instead:

```text
Your Design System
       +
Relevant Pattern
       +
Purposeful Interaction
```

This keeps the final interface cohesive.

---

# Resource Index

| Resource | Website | GitHub |
|---|---|---|
| Taste Skill | https://www.tasteskill.dev/ | https://github.com/Leonxlnx/taste-skill |
| OpenUI | https://openui.com/ | https://github.com/thesysdev/openui |
| BoardUI | https://boardui.com/ | https://github.com/BoardUI/boardui |
| Kobra Button | https://kobra.systems/components/button | — |
| Beam | https://libraries.dev/beam | — |
| Aceternity UI | https://ui.aceternity.com/ | https://github.com/aceternity-ui/ui |
| GSAP | https://gsap.com/ | https://github.com/greensock/GSAP |
| Lenis | https://lenis.darkroom.engineering/ | https://github.com/darkroomengineering/lenis |

---

# Quick Decision Guide

```text
Need better overall design?
→ Taste Skill

Building an AI interface?
→ OpenUI

Building an AI agent/workflow?
→ BoardUI

Need better buttons?
→ Kobra

Need AI borders/effects?
→ Beam

Need UI animations/components?
→ Aceternity UI

Need advanced animation?
→ GSAP

Need smooth scrolling?
→ Lenis

Need smooth scrolling + advanced scroll animation?
→ Lenis + GSAP + ScrollTrigger
```
