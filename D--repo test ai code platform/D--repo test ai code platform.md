```markdown
# Spec Tutorial Guide: Writing Effective Specs for AI-Generated Flight Info Emails

---

## Change Summary vs Draft

- Reorganized sections for better logical flow: defined Spec first, then when to write one, followed by structure, example, checklist, and platform context.
- Clarified ambiguous sentences and improved phrasing for readability and precision.
- Added a brief introduction to set context and purpose of the tutorial.
- Enhanced the "What is a Spec?" section to explicitly define its role in AI code generation.
- Improved the example section by formatting prompts and outputs consistently and clearly.
- Expanded the checklist to emphasize clarity, scope, and audience considerations.
- Strengthened the connection to the AI code-generation platform by detailing how Specs guide prompt construction, automation, and integration.
- Removed redundant horizontal rules and improved heading hierarchy for a cleaner structure.

---

## Introduction

This guide explains how to write effective **Specs** (Specifications) for AI code-generation platforms, focusing on automating the creation of customer-facing content such as daily flight information emails. A well-crafted Spec ensures that AI-generated outputs are consistent, accurate, and aligned with business goals, enabling both technical and non-technical users to automate content generation efficiently.

---

## 1. What Is a Spec? (and What It Is NOT)

A **Spec** (Specification) is a detailed, structured document that precisely defines:

- *What* content or code needs to be generated,
- *How* it should behave or appear,
- *What details* must be included or excluded.

In the context of AI code generation, a Spec acts as a blueprint that guides the AI platform to produce consistent, accurate, and useful outputs tailored to specific business or communication needs.

> **What a Spec is NOT:**
> - **Not a README:** A README explains how to use a system or codebase. A Spec defines what to generate.
> - **Not Swagger/OpenAPI:** Those describe API endpoints and data contracts. A Spec here focuses on content generation prompts and expected outputs.
> - **Not a casual note or vague idea:** Specs must be precise, structured, and actionable.

---

## 2. When to Write a Spec

Write a Spec when you want to:

- Automate the generation of structured, repeatable content (e.g., emails, reports, notifications).
- Ensure AI-generated outputs meet specific business, branding, or communication standards.
- Provide clear, unambiguous instructions to the AI platform for content or code generation.
- Empower non-technical users (product managers, marketers) to produce consistent outputs without manual intervention.

**Example scenario:** Automatically generate daily emails listing flights from Montreal to JFK with key details like departure times and airlines.

---

## 3. Standard Structure / Template of a Good Spec

A well-constructed Spec for AI-generated content typically includes the following sections:

1. **Title:** Clear and descriptive (e.g., "Daily Flight Info Email: Montreal to JFK").
2. **Purpose / Goal:** What the output should achieve or communicate.
3. **Audience:** Who will receive or use the output.
4. **Input Data / Parameters:** Data or variables the AI will incorporate (e.g., flight times, airlines).
5. **Output Format:** Expected structure, layout, and style of the generated content.
6. **Content Requirements:** Specific details to include or exclude.
7. **Tone & Style:** Desired voice (formal, friendly, professional, etc.).
8. **Examples:** Sample AI prompt and corresponding expected output.
9. **Variations / Optional Details:** How to customize or extend the Spec.
10. **Notes / Constraints:** Limitations, non-goals, or special considerations.

---

## 4. Concrete Example: Flight Info Email Spec

### Title  
Daily Flight Information Email: Montreal to JFK

### Purpose  
Generate a clear, friendly email listing daily flights from Montreal (YUL) to JFK Airport, including departure times and airlines.

### Audience  
Customers interested in flight schedules; sent by customer service or marketing teams.

### Input Data  
- List of flights, each with:  
  - Departure time (e.g., 08:30 AM)  
  - Airline name (e.g., Air Canada)  
  - Optional: Flight duration, layovers

### Output Format  
- **Subject line:** "Today's Flights from Montreal to JFK"  
- **Greeting:** e.g., "Hello,"  
- **Body:** List flights in chronological order  
- **Closing:** Friendly sign-off, e.g., "Safe travels!"

### Content Requirements  
- Include all flights departing that day.  
- Show departure time and airline for each flight.  
- Optionally include flight duration if available.  
- Avoid technical jargon.

### Tone & Style  
- Professional yet approachable and friendly.  
- Clear, concise, and easy to read.

### Example Prompt to AI  
```
Generate a friendly email listing today's flights from Montreal (YUL) to JFK Airport. Include departure times and airline names for each flight. Use a welcoming tone suitable for customers.
```

### Example Output Email  
```
Subject: Today's Flights from Montreal to JFK

Hello,

Here are the flights departing today from Montreal to JFK Airport:

- 08:30 AM — Air Canada  
- 11:15 AM — Delta Airlines  
- 02:45 PM — American Airlines  
- 06:00 PM — Air Canada  

We hope this helps you plan your day. Safe travels!

Best regards,  
Your Travel Team
```

### Variations  
- To include flight durations, update the prompt to:  
  "Include departure times, airline names, and flight durations."  
- To omit layovers, specify in the prompt:  
  "List only direct flights with no layovers."

---

## 5. Checklist for Reviewing a Spec

- [ ] Is the **purpose** clearly defined and aligned with business goals?  
- [ ] Is the **audience** and context explicitly stated?  
- [ ] Are **input data** and parameters clearly listed and unambiguous?  
- [ ] Is the **expected output format** and style described in detail?  
- [ ] Are **tone and style** instructions included to guide voice and manner?  
- [ ] Are **example prompts and outputs** provided to illustrate expectations?  
- [ ] Does it cover **optional variations** or extensions for flexibility?  
- [ ] Are **non-goals and constraints** stated to prevent scope creep?  
- [ ] Is the language **clear, concise, and user-friendly** for all stakeholders?  
- [ ] Does the Spec facilitate **automation and integration** with AI platforms?

---

## 6. How This Spec Will Be Used by the AI Code-Generation Platform

- The Spec guides the AI in **constructing precise prompts** to generate the desired email content.  
- It defines **input parameters** (e.g., flight data) that the AI will incorporate dynamically.  
- It ensures the AI output adheres to the **required format, tone, and style**, minimizing manual edits.  
- Enables **automation** of daily email content generation for timely flight updates.  
- Supports **customization** by adjusting prompt details based on Spec variations.  
- Helps maintain **consistency** across all generated emails sent to customers.  
- Facilitates integration with **GitHub repositories or PR automation** by standardizing content specs for code or templates.  
- Assists in implementing features like **authentication, logging, or metadata inclusion** by defining necessary content or data elements.

---

## Summary

Writing a clear, structured Spec is essential for effectively leveraging AI code generation platforms—especially when automating customer-facing content like daily flight emails. Use the provided template and example to create Specs that are precise, actionable, and easily understood by both humans and AI systems.

---

*End of Spec Tutorial Guide*
```