```markdown
# Spec Tutorial Guide: Writing a Spec for Automated Flight Information Emails

> _本教程指导用户如何编写规范（Spec），以便通过AI代码生成平台自动生成关于蒙特利尔至JFK每日航班的邮件内容。_

---

## Change Summary vs Draft

- Improved document structure with clearer, consistent heading levels and logical flow.
- Added a clear definition section explicitly stating what a Spec is and is not.
- Enhanced explanation of when to write a Spec with practical use cases.
- Provided a detailed, step-by-step Spec template with numbered sections for clarity.
- Included a comprehensive end-to-end example with all template sections filled.
- Added a practical checklist for Spec authors to ensure quality and completeness.
- Explicitly connected the Spec to the AI code-generation platform workflow.
- Clarified ambiguous sentences and improved tone for clarity and professionalism.

---

## 1. What is a Spec? (什么是Spec？)

A **Spec** (Specification) is a clear, structured document that precisely defines what you want the AI or system to do. It describes the expected inputs, outputs, behavior, and constraints in a way that can be reliably interpreted and implemented by an AI code-generation platform.

### What a Spec is NOT:
- **Not a README:** A README explains how to use software, but a Spec defines what the software or AI should produce.
- **Not Swagger/OpenAPI:** Swagger specs describe REST API endpoints and data formats; a Spec here focuses on defining content generation requirements.
- **Not a user manual or tutorial:** It’s a precise blueprint, not a guide for end users.

---

## 2. When to Write a Spec? (何时编写Spec？)

You should write a Spec when you want to:

- Clearly communicate requirements for automated content generation.
- Ensure consistent, repeatable AI outputs such as emails, code snippets, or reports.
- Enable non-technical users to obtain predictable, high-quality results from an AI platform.
- Define business communication templates like flight information emails, authentication notifications, or GitHub pull request summaries.

Writing a Spec helps bridge the gap between business needs and AI capabilities by providing a clear, unambiguous instruction set.

---

## 3. Standard Structure / Template of a Good Spec (规范的标准结构)

A well-written Spec typically includes the following sections:

1. **Title**  
   A concise name describing what is being specified.

2. **Purpose**  
   The reason why this Spec exists and what it aims to achieve.

3. **Scope**  
   Defines what is included and excluded to set clear boundaries.

4. **Inputs**  
   The data or parameters the AI will receive to generate content.

5. **Outputs**  
   The expected format, style, and content of the AI-generated output.

6. **Constraints & Assumptions**  
   Any rules, limitations, or assumptions that guide the generation process.

7. **Examples**  
   Sample input prompts and corresponding expected outputs to illustrate requirements.

8. **Variations**  
   Optional adjustments such as tone, style, or additional information.

9. **Review Checklist**  
   A practical list of criteria to ensure the Spec is complete and clear.

---

## 4. Concrete Example: Flight Information Email Spec

### 1. Title  
Spec for Generating Daily Flight Information Email: Montreal to JFK

### 2. Purpose  
To guide the AI in generating a professional, concise email informing recipients about daily flights from Montreal to JFK.

### 3. Scope  
- **Includes:** Origin city, destination city, flight frequency, polite greeting and closing.  
- **Excludes:** Real-time flight data, multi-leg itineraries, marketing or promotional content.

### 4. Inputs  
- `departure_city`: "Montreal"  
- `destination_city`: "JFK"  
- `frequency`: "daily"

### 5. Outputs  
A professional email containing:  
- Greeting line  
- Clear statement of flight availability  
- Flight frequency confirmation  
- Polite closing

### 6. Constraints & Assumptions  
- Flights operate every day of the week.  
- Language should be clear, professional, and concise.  
- Avoid technical jargon or complex formatting.

### 7. Examples  

**Example Prompt:**  
```
Generate a professional email informing customers about daily flights from Montreal to JFK. Include a greeting, flight details, and a polite closing.
```

**Generated Email Example:**  
```
Subject: Daily Flights from Montreal to JFK

Dear Valued Customer,

We are pleased to inform you that daily flights from Montreal to JFK are now available. You can enjoy convenient travel options every day of the week.

Please feel free to contact us for more information or to book your flight.

Best regards,  
[Your Company Name]
```

### 8. Variations  

**Example Prompt (Friendly Tone):**  
```
Generate a friendly and warm email about daily flights from Montreal to JFK, including a greeting, flight details, and closing.
```

---

## 5. Checklist for Reviewing a Spec (Spec审核清单)

- [ ] Is the purpose clearly stated?  
- [ ] Are inputs and outputs well defined and unambiguous?  
- [ ] Does the Spec explicitly exclude out-of-scope features?  
- [ ] Are assumptions and constraints clearly listed?  
- [ ] Are examples provided to illustrate expected results?  
- [ ] Is the language accessible to non-technical users?  
- [ ] Does the Spec align with the AI platform’s capabilities?  
- [ ] Is the tone and style of the output specified?  
- [ ] Is the Spec structured logically and easy to follow?

---

## 6. How This Spec Will Be Used by the AI Code-Generation Platform

- **Input Interpretation:** The platform parses the Spec to understand what content to generate.  
- **Prompt Construction:** It uses the Spec’s inputs, constraints, and examples to build precise prompts for the AI model.  
- **Output Validation:** Generated emails are checked against Spec criteria (e.g., presence of greeting, flight details, tone).  
- **Template Automation:** The Spec enables automated generation of consistent, professional emails without manual rewriting.  
- **User Guidance:** Non-technical users can rely on the Spec to obtain desired outputs by providing minimal parameters.

---

## Summary

Writing a clear and comprehensive Spec is essential for effectively leveraging AI platforms, especially for automating business communications like flight information emails. A good Spec precisely defines what you want, how it should look, and what to avoid, ensuring reliable and professional outputs every time.

---

_This tutorial demonstrated a practical example of generating daily flight emails from Montreal to JFK, illustrating how to specify inputs, outputs, tone, and structure for AI-driven content creation._
```