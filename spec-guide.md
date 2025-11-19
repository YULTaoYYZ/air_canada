```markdown
# Spec Tutorial for Automating Daily Flight Email Notifications  
航班邮件每日自动通知规格说明教程

---

## 1. What is a Spec? 什么是规格说明？

A **Spec** (Specification) is a clear, structured document that defines *what* an AI code generation platform should build or automate. It describes the desired functionality, data sources, workflows, and outputs in a formal way that the platform can understand and act upon.

> **Important:**  
> - A Spec is **NOT** a README or user manual.  
> - It is **NOT** API documentation like Swagger/OpenAPI.  
> - It is **NOT** detailed implementation code, but a high-level description with enough detail for code generation.

---

## 2. When to Write a Spec? 何时编写规格说明？

Write a Spec when you want to:  
- Automate a recurring task (e.g., daily email notifications).  
- Integrate data from external sources (e.g., flight schedules).  
- Generate code automatically to avoid manual programming.  
- Define clear inputs, processing logic, and outputs for an AI platform.

**Example scenario:**  
You want to send daily emails with Air Canada flight times from Montreal to New York, without writing the full code yourself.

---

## 3. Standard Structure of a Good Spec 优秀规格说明的标准结构

A well-written Spec usually contains the following sections:

| Section               | Description (描述)                                      |
|-----------------------|-------------------------------------------------------|
| **Title**             | Clear name of the task or automation                   |
| **Overview**          | Brief summary of what the Spec achieves                 |
| **Data Source**       | Details about APIs or data used (e.g., flight schedule)|
| **Data Query**        | How to extract or filter relevant data                  |
| **Processing Logic**  | How to format or transform the data                      |
| **Output Format**     | Email or report template, including localization        |
| **Scheduling**        | When and how often the task runs                         |
| **Assumptions**       | Any prerequisites or environment notes                   |
| **Example Output**    | Sample of the final output (e.g., email content)         |

---

## 4. Concrete Example: Daily Air Canada Flight Email Spec 实例示范

Below is a simplified Spec snippet for automating daily emails about Air Canada flights from Montreal to New York.

### 4.1 Title & Overview 标题与概述

```yaml
title: Daily Air Canada Flight Schedule Email  
overview: |
  Automatically send an email every day with today's Air Canada flight departure and arrival times  
  from Montreal (YUL) to New York (JFK). The email content is in Chinese.
```

### 4.2 Data Source 数据源定义

```yaml
data_source:
  name: FlightScheduleAPI
  description: Public or internal API providing flight schedules for Air Canada
  endpoint: https://api.example.com/flights
  auth: Bearer <API_TOKEN>  # Assumes user has API access
```

### 4.3 Data Query 查询航班数据

```yaml
query:
  airline: "Air Canada"
  from_airport: "YUL"  # Montreal
  to_airport: "JFK"    # New York
  date: "{{today}}"     # Dynamic date placeholder
```

### 4.4 Processing Logic 处理逻辑

```yaml
processing:
  - filter flights by airline and route
  - extract departure_time and arrival_time
  - format times in local timezone
```

### 4.5 Output Format: Email Template 邮件模板

```yaml
email:
  subject: "今日加拿大航空航班信息 - 蒙特利尔至纽约"
  body: |
    亲爱的用户，您好！

    以下是今天（{{today}}）加拿大航空从蒙特利尔（YUL）飞往纽约（JFK）的航班时间：

    {% for flight in flights %}
    航班号: {{flight.number}}  
    出发时间: {{flight.departure_time}}  
    到达时间: {{flight.arrival_time}}  

    {% endfor %}

    祝您旅途愉快！
```

### 4.6 Scheduling 调度设置

```yaml
schedule:
  frequency: daily
  time: "08:00"  # 8 AM local time
  timezone: "America/Toronto"
```

### 4.7 Assumptions 假设

- FlightScheduleAPI is accessible and provides up-to-date data.  
- Email service is configured with valid SMTP or platform email integration.  
- User understands basic placeholders like `{{today}}`.

---

## 5. Spec Review Checklist 规格说明审核清单

Before submitting your Spec, verify:

- [ ] Title clearly reflects the task.  
- [ ] Overview succinctly explains the goal.  
- [ ] Data source is specified with endpoint and auth details.  
- [ ] Query parameters correctly filter the needed data.  
- [ ] Processing steps are logically ordered and clear.  
- [ ] Email template includes subject and localized body.  
- [ ] Scheduling details specify frequency, time, and timezone.  
- [ ] Assumptions and prerequisites are explicitly stated.  
- [ ] Example output matches the user’s language preference (Chinese).  
- [ ] No implementation code or API key secrets are included.  
- [ ] Spec uses platform-supported syntax and placeholders.

---

## 6. How the AI Code-Generation Platform Uses This Spec 平台如何使用规格说明

1. **Parse the Spec:** The platform reads the structured Spec YAML or JSON.  
2. **Generate Data Connectors:** It creates code to connect to the flight schedule API using the provided endpoint and auth.  
3. **Build Query Logic:** It implements filtering and extraction based on query parameters.  
4. **Format Output:** It generates code to produce the email body using the template and localization.  
5. **Setup Scheduling:** It configures the platform’s scheduler to run the task daily at the specified time.  
6. **Send Email:** It integrates with the configured email service to send the formatted email automatically.  

> This process dramatically reduces manual coding effort and ensures consistent, repeatable automation.

---

## Appendix: Sample Final Email Example 最终邮件示例

```
今日加拿大航空航班信息 - 蒙特利尔至纽约

亲爱的用户，您好！

以下是今天（2024-06-10）加拿大航空从蒙特利尔（YUL）飞往纽约（JFK）的航班时间：

航班号: AC123  
出发时间: 08:30  
到达时间: 10:45  

航班号: AC456  
出发时间: 14:00  
到达时间: 16:15  

祝您旅途愉快！
```

---

## 7. Summary 总结

Writing a good Spec is key to unlocking automated code generation for tasks like daily flight email notifications. Follow the structure, be clear and concise, and include examples and assumptions. Your Spec becomes the blueprint the AI platform uses to generate reliable, localized automation code.

---

*Happy Spec Writing!*  
*祝您编写规格说明顺利！*
```