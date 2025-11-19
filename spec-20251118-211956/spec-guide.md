```markdown
# Spec Tutorial Guide: Writing Effective Specs for AI-Generated Flight Info Emails

> _本指南旨在帮助用户编写规范（Spec），以便AI代码生成平台自动生成关于蒙特利尔至JFK每日航班的邮件内容。_

---

## Change Summary vs Draft

- Reorganized sections for better logical flow: defined Spec first, then when to write one, followed by structure, examples, checklist, and platform integration.
- Clarified ambiguous sentences and improved wording for clarity and professionalism.
- Added an explicit "What a Spec is NOT" subsection to clearly distinguish Specs from other documents.
- Enhanced the Spec template section with clearer descriptions and formatting.
- Improved example formatting for readability and consistency.
- Added a practical checklist with clear review points for Spec authors.
- Strengthened the section explaining how Specs tie into the AI code-generation platform.
- Added a concise summary to reinforce key takeaways and encourage good Spec writing practices.

---

## 1. What is a Spec? (什么是规范？)

A **Spec** (Specification) is a clear, structured document that precisely defines the expected behavior, inputs, and outputs for an AI code generation task. It acts as a contract between the user and the AI system, describing *what* to generate and *how* to generate it.

### What a Spec is NOT

- **Not a README:** It is not a general project overview or user manual.
- **Not Swagger/OpenAPI:** It does not describe REST API endpoints or technical API contracts.
- **Not raw code:** It is not implementation code but a detailed description guiding code or content generation.

---

## 2. When to Write a Spec

Write a Spec when you want to:

- Automate content generation (e.g., emails, reports) with consistent quality.
- Enable AI to generate code or text based on structured inputs.
- Define clear expectations for output format, style, and content.
- Facilitate collaboration across teams by providing a shared understanding of requirements.

**Example use case:** You want the AI platform to generate daily emails informing customers about flights from Montreal to JFK, including flight frequency and details, in a professional tone.

---

## 3. Standard Structure of a Good Spec

A well-crafted Spec typically includes the following sections:

| Section               | Description                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------|
| **Title**             | Concise name describing the generation task (e.g., "Daily Flight Info Email from Montreal")  |
| **Purpose / Goal**    | What the generated content or code should achieve                                            |
| **Inputs**            | Required input parameters (e.g., departure city, destination, frequency)                      |
| **Output**            | Expected output format and style (e.g., email text, tone, length limits)                      |
| **Constraints**       | Any limitations or assumptions (e.g., static data only, no real-time API calls)               |
| **Examples**          | Sample prompts and corresponding expected outputs                                            |
| **Notes / Assumptions** | Additional clarifications such as time zones, frequency details, or domain-specific info    |

---

## 4. Concrete Examples

### Example 1: Spec for Generating Daily Flight Info Email

```yaml
Title: Daily Flight Info Email from Montreal to JFK

Purpose:
  Generate a concise, polite email informing customers about daily flights from Montreal (YUL) to JFK Airport.

Inputs:
  - departure_city: Montreal
  - destination_city: JFK
  - frequency: daily

Output:
  Format: Plain text email
  Tone: Professional and polite
  Length: Under 200 words
  Content:
    - Greeting
    - Flight route (Montreal to JFK)
    - Flight frequency (daily)
    - Closing remark

Constraints:
  - Use static flight information; no real-time data integration.
  - Avoid booking or ticketing details.

Example Prompt:
  "Please generate a professional email informing customers about daily flights from Montreal to JFK."

Example Output:
  |
  Dear Valued Customer,

  We are pleased to inform you that there are daily flights operating between Montreal (YUL) and JFK Airport. Whether you are traveling for business or leisure, these flights offer convenient schedules to suit your needs.

  Should you require any assistance or further information, please do not hesitate to contact us.

  Best regards,
  Your Travel Team
```

---

### Example 2: Variation with Added Flight Time Info and Friendly Tone

```yaml
Title: Friendly Daily Flight Email with Times

Purpose:
  Generate a friendly, informative email including daily flights and approximate departure times.

Inputs:
  - departure_city: Montreal
  - destination_city: JFK
  - frequency: daily
  - flight_times: "8:00 AM and 6:00 PM"

Output:
  Format: Plain text email
  Tone: Friendly and approachable
  Length: Under 200 words

Example Prompt:
  "Generate a friendly email about daily flights from Montreal to JFK departing at 8 AM and 6 PM."

Example Output:
  |
  Hello,

  Great news! We have daily flights from Montreal to JFK departing at 8:00 AM and 6:00 PM. These convenient times make it easy to plan your trip whether it’s for work or pleasure.

  Feel free to reach out if you have any questions.

  Cheers,
  Your Travel Team
```

---

## 5. Checklist for Reviewing a Spec

Before finalizing your Spec, verify the following:

- [ ] Is the **purpose** clearly stated and aligned with user needs?
- [ ] Are all **input parameters** explicitly defined and unambiguous?
- [ ] Is the **output format** and style clearly described, including tone and length?
- [ ] Are **constraints and assumptions** documented to set boundaries?
- [ ] Are there **concrete examples** of prompts and expected outputs to guide AI generation?
- [ ] Is the language clear, professional, and free of ambiguity?
- [ ] Does the Spec avoid mixing implementation details with requirements?
- [ ] Is the Spec scoped properly, avoiding out-of-scope features like real-time data integration if not supported?

---

## 6. How This Spec Is Used by the AI Code-Generation Platform

- **Input Interpretation:** The platform reads the Spec to identify required inputs (e.g., departure city, destination).
- **Prompt Construction:** It leverages the Spec’s examples, constraints, and output requirements to build effective prompts for the AI model.
- **Output Validation:** Generated content is checked against the Spec’s criteria for format, tone, and length to ensure compliance.
- **Automation:** Enables automatic generation of consistent, high-quality emails without manual rewriting.
- **Customization:** Users can adjust Spec inputs (e.g., change cities or tone) to quickly generate tailored emails.

---

## 7. Summary

Writing a good Spec is essential to unlock the full potential of AI code generation platforms. For generating daily flight info emails:

- Clearly define **what** to generate and **how** (content, tone, format).
- Specify all **inputs** and **constraints** upfront.
- Provide concrete **examples** to guide AI output.
- Use the Spec to automate consistent, professional communication with customers.

---

*Happy Spec Writing!*
```