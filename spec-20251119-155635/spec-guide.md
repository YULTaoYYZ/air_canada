```markdown
# Spec Tutorial Guide: Writing Effective Specs for AI-Generated Flight Information Emails

---

## Change Summary vs Draft

- Reorganized sections for better logical flow and clarity.
- Added a clear definition of what a Spec is and is not, emphasizing its role in AI prompt engineering.
- Clarified ambiguous sentences and improved tone for practical guidance.
- Enhanced the Spec template section with explicit headings and instructions.
- Included a more detailed explanation of when and why to write a Spec.
- Improved example formatting and added context to better illustrate usage.
- Strengthened the checklist to ensure completeness and usability.
- Made the connection to AI code-generation platforms more explicit and actionable.

---

## 1. What is a Spec?

A **Spec** (Specification) is a clear, structured document that precisely defines what a system, feature, or output should do or contain. It acts as a blueprint that guides developers, AI models, or automation tools to produce consistent and expected results.

### What a Spec is NOT:
- It is **not** a README (which explains how to use a system).  
- It is **not** Swagger/OpenAPI (which documents APIs).  
- It is **not** a user manual or marketing copy.  
- It is **not** raw data or unstructured notes.

### In Our AI Code-Generation Context:
A Spec defines how to prompt the AI to generate a professional, clear email about daily flights from Montreal to JFK, specifying required content, format, tone, and style. It bridges human intent and AI execution to ensure reliable, repeatable outputs.

---

## 2. When and Why to Write a Spec

Write a Spec when you need to:

- Clearly communicate requirements to AI or developers for automated content generation.  
- Ensure consistent, repeatable outputs from AI code-generation platforms.  
- Define the structure, tone, and key information for business communications or other automated documents.  
- Enable non-technical users or product managers to create reliable prompts without guesswork or trial-and-error.

**Example Use Case:**  
You want the AI platform to generate daily flight information emails that are professional, concise, and informative, tailored for your business audience.

---

## 3. Standard Structure / Template of a Good Spec

A well-crafted Spec for AI-generated emails should include the following sections:

### 3.1 Title & Purpose  
- Clearly state what is being generated and why.  
- Example: "Daily Flight Information Email from Montreal to JFK."

### 3.2 Audience  
- Define who will read or use the output (e.g., business users, travelers).  
- This guides tone and content choices.

### 3.3 Input / Prompt Requirements  
- Specify what information the AI should receive or assume.  
- Include fixed data or variables (e.g., flight schedules, airlines).  
- Clarify any default assumptions.

### 3.4 Output Requirements  
- Describe the expected format and structure (subject line, greeting, body, closing).  
- Detail content elements (flight times, airlines, travel tips).  
- Provide tone and style guidelines (formal, polite, concise).  
- Include word count or length limits if applicable.

### 3.5 Assumptions & Constraints  
- Note any static or dynamic data limitations (e.g., no real-time flight updates).  
- Specify what is out of scope (e.g., no booking info, no exhaustive travel advice).

### 3.6 Examples  
- Provide sample prompt text to guide AI input.  
- Include one or more generated email samples illustrating tone and format variations.

### 3.7 Review Checklist  
- List criteria to verify the Spec’s clarity, completeness, and usability.

---

## 4. Concrete Examples

### 4.1 Sample Prompt Text (for AI)

```
Generate a professional email informing recipients about daily flights from Montreal to JFK airport.  
Include departure times, airlines operating these flights, and a brief travel tip.  
Use a polite and business-appropriate tone, keeping the email under 200 words.  
Assume flights depart every two hours from 6 AM to 10 PM.  
Start with a clear subject line and greeting, and close with a courteous sign-off.
```

### 4.2 Generated Email Example (Formal Tone)

**Subject:** Daily Flight Schedule from Montreal to JFK Airport

Dear Valued Traveler,

We are pleased to provide you with the daily flight schedule from Montreal to JFK Airport. Flights operate every two hours starting at 6:00 AM through 10:00 PM, serviced by Air Canada and Delta Airlines.

Please arrive at the airport at least 90 minutes before departure to allow for check-in and security procedures. Remember to carry valid identification and your boarding pass.

Should you have any questions, feel free to contact our support team.

Best regards,  
Travel Coordination Team

---

### 4.3 Variation: Informal Tone Example

**Subject:** Your Daily Montreal to JFK Flight Info

Hi there,

Here’s the daily rundown for flights from Montreal to JFK. You can catch flights every two hours from 6 AM to 10 PM, with Air Canada and Delta Airlines operating.

Tip: Arrive early to breeze through check-in and security. Don’t forget your ID and boarding pass!

Safe travels,  
The Travel Team

---

## 5. Checklist for Reviewing a Spec

- [ ] Is the purpose clearly stated?  
- [ ] Is the target audience defined?  
- [ ] Are input requirements and assumptions explicit?  
- [ ] Does the Spec specify output format and content clearly?  
- [ ] Is tone/style guidance included?  
- [ ] Are examples provided to illustrate expectations?  
- [ ] Are constraints and non-goals clearly mentioned?  
- [ ] Is the Spec concise, unambiguous, and actionable?  
- [ ] Does the Spec enable consistent AI-generated outputs?  
- [ ] Is the Spec reusable and easy to customize for similar tasks?

---

## 6. How This Spec Will Be Used by the AI Code-Generation Platform

- The platform ingests the Spec to **generate prompts** that guide the AI in producing the desired email content.  
- It ensures the AI output matches the defined structure, tone, and content requirements.  
- Non-technical users or product managers can **reuse and customize** the Spec to generate consistent business emails without deep AI knowledge.  
- The Spec acts as a **contract** between human intent and AI execution, improving quality and reducing manual edits.  
- It supports automation workflows, for example:  
  - Automatically generating daily flight info emails for mailing lists.  
  - Integrating with GitHub PR comments to update travel info in project communications.  
  - Adding authentication or logging info in generated emails if needed (extensible Spec sections).

---

## Appendix: Spec Template Summary

Use this template as a starting point for your Specs:

```markdown
# Spec Title

## Purpose  
Describe what is being generated and why.

## Audience  
Define who will read or use the output.

## Input / Prompt Requirements  
List required inputs, fixed data, and assumptions.

## Output Requirements  
Specify format, content, tone, style, and length.

## Assumptions & Constraints  
Clarify data limitations and out-of-scope elements.

## Examples  
Provide sample prompts and generated outputs.

## Review Checklist  
Include criteria to verify completeness and clarity.
```

---

*By following this guide, users can create precise, practical Specs that enable AI platforms to generate professional, informative flight information emails efficiently and reliably.*
```