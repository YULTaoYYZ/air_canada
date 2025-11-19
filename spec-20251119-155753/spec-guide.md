```markdown
# Spec Tutorial Guide for AI-Generated Flight Information Emails

---

## Change Summary vs Draft

- Reorganized sections for better logical flow and clarity.
- Clarified and expanded the definition of what a Spec is and is not.
- Improved explanation of when to write a Spec with clearer use cases.
- Enhanced the Spec template section with brief descriptions for each element.
- Reformatted the concrete example for better readability and consistency.
- Added explicit connection to the AI code-generation platform context throughout.
- Refined the checklist to be more actionable and clear.
- Improved tone for clarity, professionalism, and practical guidance.

---

## 1. What is a Spec? (and What It Is NOT)

A **Spec** (Specification) is a clear, structured document that precisely defines what a system, feature, or output should do, look like, or contain. It acts as a blueprint or contract that guides developers, AI models, or automation platforms in generating or implementing the desired functionality or content.

### What a Spec is NOT:

- **Not a README:** A README explains how to use or install software, whereas a Spec defines *what* the software or output should produce.
- **Not Swagger/OpenAPI:** Swagger documents API endpoints and data contracts; a Spec for AI-generated content focuses on describing the expected output format, content, and style.
- **Not a user manual or marketing copy:** It is a technical and functional description, not promotional or instructional material.

---

## 2. When to Write a Spec

Write a Spec when you need to:

- Provide clear, repeatable instructions for AI or developers to generate content or code.
- Ensure consistency, quality, and correctness in automated outputs such as emails, reports, or code snippets.
- Communicate detailed requirements for new features or automation tasks (e.g., daily flight information emails).
- Enable non-technical users to precisely specify their needs for AI code generation or automation.

---

## 3. Standard Structure / Template of a Good Spec

A well-crafted Spec typically includes the following sections:

1. **Title:** A concise, descriptive name of the feature or output.
2. **Purpose:** The reason the Spec exists and the problem it solves.
3. **Scope:** What is included and excluded from this Spec.
4. **Audience:** Who will use or benefit from this Spec.
5. **Inputs:** Data or parameters required (e.g., flight times, airline names).
6. **Outputs:** The expected results or generated content (e.g., email body).
7. **Content Requirements:** Specific details or elements that must be included.
8. **Format & Style:** Tone, language, and formatting guidelines.
9. **Examples:** Sample inputs and corresponding outputs.
10. **Variations:** Optional customizations or alternative versions.
11. **Review Checklist:** Criteria to verify completeness and correctness.
12. **Usage in AI Platform:** How the Spec guides AI code generation and automation.

---

## 4. Concrete Example: Daily Flight Information Email Spec

### Title

**Daily Montreal to JFK Flight Info Email**

### Purpose

To generate a professional daily email informing recipients about available flights from Montreal to JFK, including times, airlines, and frequency.

### Scope

- Includes flight times, airline names, and flight frequency.
- Excludes real-time data fetching or API integration.
- Focuses on clear, polite business communication.

### Audience

Users of the AI code generation platform who want to automate sending daily flight information emails.

### Inputs

- List of flights, each containing:
  - Departure time (e.g., 08:00 AM)
  - Arrival time (e.g., 10:30 AM)
  - Airline name (e.g., Air Canada)
  - Frequency (e.g., daily)

### Outputs

- A plain-text email body containing:
  - A polite greeting
  - Flight details presented clearly in a list or table format
  - A courteous closing statement

### Content Requirements

- Include all provided flight details without omission.
- Maintain a professional and polite tone throughout.
- Use simple formatting compatible with standard email clients.

### Format & Style

- Language: English
- Tone: Formal business
- Structure: Clear paragraph breaks with bullet points or numbered lists for flight details

### Example Prompt (Input to AI)

```
Generate a professional email informing recipients about daily flights from Montreal to JFK. Include flight times, airlines, and frequency. Use a polite greeting and closing.
Flight details:
- Air Canada: Departs 08:00 AM, Arrives 10:30 AM, daily
- Delta Airlines: Departs 12:00 PM, Arrives 02:30 PM, daily
- American Airlines: Departs 05:00 PM, Arrives 07:30 PM, daily
```

### Example Output Email

```
Subject: Daily Flight Information: Montreal to JFK

Dear Valued Customer,

We are pleased to provide you with the schedule of daily flights from Montreal to JFK:

- Air Canada: Departs at 08:00 AM, Arrives at 10:30 AM
- Delta Airlines: Departs at 12:00 PM, Arrives at 02:30 PM
- American Airlines: Departs at 05:00 PM, Arrives at 07:30 PM

Please feel free to contact us if you need further assistance.

Best regards,  
Your Flight Info Team
```

### Variations

- Adjust the tone to be more casual or more formal depending on the audience.
- Add additional details such as terminal or gate information if available.
- Include notes about flight frequency (e.g., "operates daily except Sundays").

---

## 5. Checklist for Reviewing a Spec

- [ ] Is the purpose clearly and succinctly defined?
- [ ] Are all inputs and outputs explicitly described and unambiguous?
- [ ] Are out-of-scope features or limitations clearly stated?
- [ ] Are formatting, tone, and style requirements specified?
- [ ] Are example prompts and expected outputs provided to illustrate usage?
- [ ] Is the Spec understandable by both technical and semi-technical users?
- [ ] Does the Spec align with the AI platform’s capabilities and constraints?
- [ ] Are variations and customization options documented?
- [ ] Is the language clear, concise, professional, and free of ambiguity?

---

## 6. How This Spec Will Be Used by the AI Code-Generation Platform

- **Input Interpretation:** The platform parses the Spec to identify required data fields (e.g., flight times, airline names).
- **Prompt Generation:** It constructs AI prompts based on the Spec’s structure, tone, and content requirements.
- **Content Generation:** The AI produces email content that adheres to the Spec’s formatting, style, and content rules.
- **Customization:** Users can adjust inputs or tone parameters to tailor the output to their needs.
- **Automation:** Generated emails can be automatically sent or integrated into workflows such as GitHub PR comments or notifications.
- **Validation:** The platform can apply the Spec’s review checklist to verify output quality before deployment.

---

## Summary

Writing a clear and detailed Spec is essential for successful AI-driven automation, especially for tasks like generating daily flight information emails. By explicitly defining purpose, inputs, outputs, style, and examples, you enable the AI platform to consistently produce professional, accurate, and useful content tailored to your needs.

---

*End of Spec Tutorial Guide*
```