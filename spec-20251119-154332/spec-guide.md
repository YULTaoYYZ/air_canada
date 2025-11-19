```markdown
# Spec Tutorial Guide: Writing Effective Specs for AI-Generated Flight Information Emails

---

## Change Summary vs Draft

- Reorganized sections for better logical flow: defined what a Spec is first, then when to write one, followed by the template, examples, checklist, and AI platform context.
- Clarified ambiguous sentences and improved wording for clarity and professionalism.
- Added explicit "What a Spec is NOT" section to clearly differentiate Specs from other documents.
- Enhanced the template section with consistent subheadings and clearer explanations.
- Expanded the AI platform context section to explicitly tie Spec usage to AI code-generation workflows.
- Improved formatting and consistency in examples and checklist.
- Added a brief introduction and conclusion to frame the tutorial.
- Removed redundant or overly casual language to maintain a practical, clear tone.

---

## Introduction

This guide explains how to write effective **Specs** (Specifications) for AI code-generation platforms, using the example of generating daily flight information emails. A well-crafted Spec ensures that AI produces consistent, accurate, and useful outputs tailored to your needs.

---

## 1. What is a Spec? (什么是Spec？)

A **Spec** (Specification) is a detailed, structured document that clearly defines the requirements and expected behavior of a feature or task for an AI code-generation platform. It acts as a precise blueprint guiding the AI to produce the desired output.

### What a Spec is NOT

- **Not a README:** A README explains how to use a system or repository. A Spec defines what to build or generate.
- **Not Swagger/OpenAPI:** Specs here are not API contracts but detailed task descriptions for AI prompt generation.
- **Not vague or high-level:** A Spec must be concrete and actionable, avoiding ambiguity.

---

## 2. When to Write a Spec? (何时撰写Spec？)

Write a Spec when you want to:

- Automate generation of structured content, such as emails, reports, or code snippets.
- Define clear input-output expectations for AI tasks.
- Ensure consistency and quality in AI-generated artifacts.
- Enable non-technical stakeholders (e.g., product managers, marketers) to specify requirements precisely.
- Document requirements for features involving automation in GitHub repositories, authentication flows, logging, or communication.

**Example Context:**  
You want to generate daily email summaries about flights from Montreal to JFK, specifying flight times, airlines, and frequency.

---

## 3. Standard Structure / Template of a Good Spec (标准结构模板)

A well-written Spec typically includes the following sections:

### 3.1 Title  
A clear and concise title describing the task.  
*Example:* "Daily Flight Information Email: Montreal to JFK"

### 3.2 Purpose / Goal  
Describe what the Spec aims to achieve.  
*Example:* "Generate a professional email listing daily flights from Montreal to JFK."

### 3.3 Scope  
Define what is included and excluded.  
- **Included:** Flight times, airlines, frequency, email tone.  
- **Excluded:** Real-time data integration, email sending.

### 3.4 Audience  
Identify who will use or benefit from this Spec.  
*Example:* Product managers, customer service agents, AI platform users.

### 3.5 Requirements / Details  
Specify inputs, outputs, formats, and variations.  
- **Input:** Static flight data (times, airlines, frequency).  
- **Output:** A clear, concise, professional email.  
- **Format:** Simple, easy-to-read email layout.  
- **Variations:** Formal vs. casual tone, optional baggage information.

### 3.6 Assumptions  
List assumptions that constrain or clarify the Spec.  
*Example:* Flight frequency is daily; airlines are fixed; no live updates.

### 3.7 Examples  
Provide sample prompts and expected AI-generated outputs to illustrate the desired result.

### 3.8 Review Checklist  
Include criteria to verify the Spec’s completeness and clarity.

---

## 4. Concrete Examples (具体示例)

### Example 1: Sample Prompt for AI

```
Generate a professional email for customers listing all daily flights from Montreal (YUL) to JFK airport. Include flight times, airlines, and frequency. Use a formal tone.
```

### Example 2: Generated Email Output

```
Subject: Daily Flight Schedule from Montreal to JFK

Dear Valued Customer,

Please find below the daily flights available from Montreal (YUL) to JFK Airport:

- Air Canada: 08:00 AM, 02:00 PM, 07:00 PM  
- Delta Airlines: 09:30 AM, 03:30 PM  
- American Airlines: 11:00 AM, 05:00 PM

Flights operate every day of the week. Please arrive at least 2 hours before departure.

Best regards,  
Customer Service Team
```

### Example 3: Variation - Casual Tone with Baggage Info

```
Subject: Your Daily Flights from Montreal to JFK

Hi there!

Here are the flights you can catch daily from Montreal to JFK:

- Air Canada (08:00 AM, 02:00 PM, 07:00 PM) – Carry-on baggage allowed.  
- Delta Airlines (09:30 AM, 03:30 PM) – Check baggage fees apply.  
- American Airlines (11:00 AM, 05:00 PM) – Complimentary snacks included.

Safe travels!

Cheers,  
The Flight Info Team
```

---

## 5. Checklist for Reviewing a Spec (Spec审核清单)

- [ ] Is the purpose clearly stated?  
- [ ] Are the inputs and outputs explicitly defined?  
- [ ] Is the scope well-scoped with inclusions and exclusions?  
- [ ] Is the target audience specified?  
- [ ] Are assumptions documented?  
- [ ] Are examples provided to illustrate expected results?  
- [ ] Is the language clear, concise, and professional?  
- [ ] Does it avoid ambiguity or vague instructions?  
- [ ] Are variations or optional details explained?  
- [ ] Is the format and tone of the output described?

---

## 6. How This Spec Will Be Used by the AI Code-Generation Platform

- **Prompt Engineering:** The Spec guides how to craft prompts that the AI understands to generate the desired email content.
- **Template Generation:** The platform uses the Spec to build reusable templates for daily flight emails.
- **Customization:** Users can adjust parameters (e.g., tone, details) based on Spec guidelines to tailor outputs.
- **Automation:** Enables automated generation of consistent, professional emails without manual writing.
- **Quality Control:** The Spec serves as a benchmark to evaluate AI-generated outputs for completeness and correctness.
- **Integration:** Although this Spec excludes email sending, it can integrate with GitHub automation or authentication features to trigger generation based on schedules or user requests.

---

## Conclusion

Writing a clear, detailed Spec is essential for effectively leveraging AI code-generation platforms. By defining precise requirements, scope, and examples—such as daily Montreal to JFK flight emails—you ensure the AI produces valuable, consistent, and professional outputs tailored to your audience’s needs.

---

*End of Spec Tutorial Guide*
```