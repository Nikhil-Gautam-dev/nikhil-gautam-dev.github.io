---
title: "We Built Software for Humans. What Happens When AI Becomes the User?"
description: "As AI agents become primary users of software, applications are shifting from human-paced visual interfaces to structured capability layers with human oversight."
date: 2026-12-10
category: "Engineering"
tags: ["ai-agents", "architecture", "software-engineering", "mcp", "api", "ux"]
draft: false
readingTime: 4
coverImage: "/blog/we-built-software-for-humans.png"
---

Since the very beginning of software development, we have been focused on building systems consumable by humans. We've spent decades making software easier to interact with. Buttons, forms, menus, dashboards, visual feedback—all of these exist to make our systems understandable and usable by people.

But here is something interesting: humans are actually quite inefficient at operating software.

That might sound like a strange statement at first, but bear with me.

Our users are diverse—some are young, some are older, some are technically experienced, and others are using a computer for the first time. They all have different expectations, preferences, and ways of understanding things. As developers, we have to account for all of them.

To make a complex system usable for everyone, we break simple operations into multi-step wizards, tooltips, search filters, and confirmation dialogs. What could be a single backend action turns into five separate screens just so a user doesn't feel overwhelmed.

Think about what actually happens when you click a button to perform an operation. Behind that button, there might be several API calls, database transactions, validations, and background processes. The system might complete all of those operations in milliseconds, yet we still need to show loading indicators, progress states, and confirmation messages.

Why? Because humans need time to understand what's happening.

We've essentially built an entire interaction layer on top of our systems—not just to make them work, but to slow them down to human speed while hiding the underlying complexity.

And honestly, it works. Visual interfaces also give users something crucial: trust, visibility, and a chance to catch mistakes before anything irreversible happens. We've become really good at building software this way.

But AI changes the equation.

AI can process structured information, follow instructions, and interact with multiple systems far faster than a human can navigate traditional interfaces. More importantly, it doesn't need the interaction patterns we've spent decades perfecting.

It doesn't need a well-designed button to trigger an operation. It doesn't need to click through five different screens to find a setting. It doesn't need a visual loading indicator to know a request is still processing.

It needs capabilities, clear instructions, structured inputs, and predictable outputs.

And this is where our traditional approach to building software starts to get interesting.

Imagine a hospital management system. Today, a receptionist might have to open an application, navigate to patient registration, fill in fifteen fields across multiple tabs, select a doctor, and schedule an appointment.

An AI agent performing the same task doesn't need any of those screens. It needs access to a capability such as `register_patient`, a well-defined input schema, the required permissions, and a structured response telling it whether the operation succeeded. If anything is ambiguous or high-risk, it can surface a single confirmation prompt to the receptionist instead of making them do the data entry by hand.

Of course, the underlying complexity doesn't disappear. Authentication, authorization, validation, error handling, and business rules still matter. In fact, they become even more important when an agent can act autonomously.

We've already started moving in this direction.

APIs have allowed systems to talk to other systems for decades. More recently, protocols like MCP have made it easier to expose tools and context directly to AI applications.

But we haven't figured everything out yet. Exposing capabilities isn't just a technical challenge—it raises hard questions about security, prompt injection, tool overload, and whether companies even want their products reduced to invisible utilities behind someone else's agent. We also still need better ways for agents to discover capabilities, understand their constraints, and interact with them reliably.

And here is what I find most interesting.

We've spent years asking ourselves how to make software easier for humans to operate. We've built entire engineering disciplines around user experience, accessibility, and interface design.

Those disciplines aren't going away, because humans still need to review outcomes, handle edge cases, and make final decisions. But as agents take over the step-by-step execution, the role of the human interface shifts from data entry and navigation to oversight and control.

Maybe future applications will split cleanly along that line: a capability layer designed for agents to execute, and a visual layer designed for humans to supervise. Maybe we'll eventually have a standard way for agents to discover and consume software capabilities without requiring developers to build custom integrations for everything.

I don't know what that standard will look like yet. Existing protocols might evolve, or something entirely new might emerge.

But we are approaching a point where developers will have to ask themselves a different question when building software:

**Are we building this system for someone to use, or something to use?**

And the answer to that might change quite a lot about how we build software in the coming years.

— _Nikhil Gautam_
