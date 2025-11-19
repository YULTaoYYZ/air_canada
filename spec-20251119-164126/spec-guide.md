```markdown
# Flight Tracker: Montreal <> New York Daily Flight Status Application

---

## Change Summary vs Draft

- Reorganized sections for clearer logical flow: Context, Goals, Features, Data Model, Constraints, Tech Stack, Example Scenarios.
- Clarified ambiguous phrases and improved consistency in terminology (e.g., "near-real-time" → "near real-time").
- Added explicit mention of authentication and logging considerations under Security.
- Enhanced the data model section with clearer field explanations and types.
- Improved API endpoint descriptions and added notes on response formats and error handling.
- Expanded constraints to explicitly mention email notifications as a future feature.
- Refined example scenarios for clarity and completeness.
- Removed redundant or unclear notes and integrated bilingual UI details into relevant sections.

---

## 1. Project Context and Main Use Cases

This project is a lightweight application designed to track and display daily flight arrivals and departures exclusively between Montreal (YUL) and New York (JFK, LGA, EWR) airports. It serves as a quick-reference tool for:

- **Travelers** planning trips between Montreal and New York who want to check flight statuses in near real-time.
- **Airport staff and airline personnel** needing immediate access to up-to-date flight information for operational awareness.
- **General users** interested in monitoring flight activity on this specific route.

The app relies on a reliable external flight data API providing real-time updates on flight schedules and statuses. It is optimized for both mobile and web platforms with a clean, bilingual (English and Simplified Chinese) interface.

---

## 2. Goals and Non-Goals

### Goals

- Provide accurate, up-to-date flight status information for all daily flights between Montreal and New York.
- Display key flight details: flight number, origin/destination, scheduled departure/arrival times, actual times, and current status (e.g., On Time, Delayed, Cancelled).
- Support automatic periodic data refresh (configurable between 5 and 15 minutes) and manual user-triggered refresh.
- Offer a daily summary view listing all flights for the day.
- Notify users of significant delays or cancellations via in-app alerts; push and email notifications are planned as future enhancements.
- Support bilingual UI with seamless switching between English and Simplified Chinese.

### Non-Goals

- No coverage of flights outside the Montreal-New York route.
- No flight booking, ticket purchasing, or payment processing functionality.
- No inclusion of detailed airport services, amenities, or ground transportation information.
- No historical flight data storage or analytics features.

---

## 3. Main APIs and Features

### Backend RESTful API Endpoints

| Endpoint                       | Method | Description                                      | Notes                                      |
|-------------------------------|--------|------------------------------------------------|--------------------------------------------|
| `/flights/today`               | GET    | Retrieve all flights scheduled today between Montreal and New York | Returns JSON list sorted by scheduled departure time. Supports pagination if needed. |
| `/flights/{flightNumber}`      | GET    | Get detailed status of a specific flight       | Includes scheduled and actual times, current status, and delay info. Returns 404 if flight not found. |
| `/flights/alerts`              | GET    | Get current alerts for flights with significant delays or cancellations | Returns filtered subset of `/flights/today` with alert details. |
| `/flights/refresh`             | POST   | Trigger manual refresh of flight data from external API | Rate-limited to prevent abuse; requires authentication. |
| `/settings/language`           | PUT    | Set user preferred language (`en` or `zh`)     | Affects UI language preference stored per user/session. |

### Frontend Features

- **Daily Summary View:** Displays all flights with key information (flight number, origin/destination, scheduled and actual times, status).
- **Flight Detail View:** Shows detailed information for a selected flight.
- **Status Indicators:** Color-coded statuses (green = On Time, yellow = Delayed, red = Cancelled) for quick visual recognition.
- **Auto Refresh:** Automatically refreshes flight data every 5 to 15 minutes in the background.
- **Manual Refresh Button:** Allows users to manually refresh flight data on demand.
- **Alerts Section:** Highlights flights with significant delays or cancellations.
- **Language Toggle:** Enables switching the UI language between English and Simplified Chinese.
- **Responsive UI:** Fully functional on both mobile and desktop browsers with adaptive layouts.

---

## 4. Data Model Sketch

```json
Flight {
  flightNumber: string,          // e.g., "AC123"
  origin: string,                // Airport name and code, e.g., "Montreal (YUL)"
  destination: string,           // Airport name and code, e.g., "New York (JFK)"
  scheduledDeparture: string,    // ISO 8601 datetime string
  actualDeparture: string|null,  // ISO 8601 datetime or null if not departed
  scheduledArrival: string,      // ISO 8601 datetime string
  actualArrival: string|null,    // ISO 8601 datetime or null if not arrived
  status: "On Time" | "Delayed" | "Cancelled", // Current flight status
  delayMinutes: number|null,     // Number of minutes delayed; null if on time or cancelled
  lastUpdated: string            // ISO 8601 datetime when flight data was last updated
}

Alert {
  flightNumber: string,
  alertType: "Delay" | "Cancellation",
  message: string,               // Human-readable alert message
  severity: "Low" | "Medium" | "High",
  timestamp: string              // ISO 8601 datetime when alert was generated
}
```

---

## 5. Constraints and Important Considerations

### Security

- API keys for the external flight data API must be securely stored on the backend and never exposed to the frontend.
- The `/flights/refresh` endpoint is rate-limited and requires authentication to prevent abuse.
- All client-server communication must use HTTPS to ensure data privacy and integrity.
- Minimal user data is stored; no personal information is collected or retained.
- Logging of API access and errors should be implemented for monitoring and troubleshooting, ensuring logs do not contain sensitive data.

### Performance

- Flight data refresh interval is configurable, with a default of 10 minutes and adjustable between 5 and 15 minutes based on external API rate limits.
- Flight data is cached in the backend (e.g., Redis or SQLite) to reduce external API calls and improve response times.
- API responses are optimized to be lightweight JSON to minimize mobile data usage and improve frontend performance.

### Notifications

- In-app alerts notify users of significant flight delays or cancellations.
- Push and email notifications are planned as optional future features.

---

## 6. Recommended Technology Stack

- **Backend:** Node.js with Express or Python Flask/FastAPI for REST API development.
- **External API Integration:** REST client with robust retry and error handling mechanisms.
- **Frontend:** React or Vue.js with internationalization (i18n) support for bilingual UI.
- **Data Storage:** In-memory cache (Redis) or lightweight database (SQLite) for flight data caching.
- **Hosting:** Cloud platform (AWS, GCP, Azure) with HTTPS support and scalable infrastructure.

---

## 7. Example User Flows and Scenarios

### Scenario 1: Traveler Checking Flight Status

1. User opens the app on a mobile device.
2. The app loads and displays the daily summary of all Montreal-New York flights.
3. User notices flight AC123 scheduled to depart at 14:00, currently marked as "On Time".
4. User taps on flight AC123 to view detailed status.
5. The detailed view shows scheduled vs actual departure and arrival times, with status "On Time".
6. User switches the UI language to Simplified Chinese; the interface updates immediately.
7. User manually refreshes the data to ensure the latest flight status is displayed.

### Scenario 2: Airport Staff Monitoring Delays

1. Airport staff accesses the alerts section on a desktop browser.
2. The alerts list shows flight AC456 delayed by 45 minutes.
3. Staff clicks on the alert to view detailed flight information, including estimated new departure time.
4. Staff uses this information for operational decisions and passenger announcements.

### Scenario 3: Automatic Data Refresh

1. The backend automatically fetches updated flight data from the external API every 10 minutes.
2. Updated flight statuses, including delays and cancellations, are cached.
3. The frontend periodically polls the backend or receives push updates to refresh displayed data automatically.
4. Users see near real-time flight information without needing to manually refresh.

---

# 附注

- 本应用专注于蒙特利尔与纽约之间的航班信息，确保数据精准及时。
- 支持中英文切换，方便不同语言用户使用。
- 设计简洁，适合移动端和桌面端访问。

---
```