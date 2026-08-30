# LinkedIn Profile API Wrapper

A high-performance, asynchronous REST API built with FastAPI that reverse-engineers LinkedIn's internal Voyager API. It accepts a standard LinkedIn public profile URL and returns a cleanly structured, strictly-typed JSON response containing the user's professional data.

##  Live Demo & Documentation

* **Live API Endpoint:** `https://[YOUR-RENDER-URL].onrender.com/api/profile`
* **Interactive Swagger UI:** `https://[YOUR-RENDER-URL].onrender.com/docs`

##  Tech Stack

* **Framework:** FastAPI (Python)
* **Data Validation:** Pydantic v2
* **HTTP Client:** HTTPX (Asynchronous)
* **Server:** Uvicorn
* **Deployment:** Render (Automated HTTPS)

##  API Usage

### `POST /api/profile`

**Request Body (`application/json`):**
```json
{
  "url": "[https://www.linkedin.com/in/aditya-chavhan-2210adi/](https://www.linkedin.com/in/aditya-chavhan-2210adi/)"
}

Success Response (200 OK):

{
  "first_name": "Aditya",
  "last_name": "Chavhan",
  "headline": "Junior Software Automation Engineer...",
  "location": "Mumbai Metropolitan Region",
  "about": "Currently serving as a Junior...",
  "profile_picture_url": "[https://media.licdn.com/dms/image/](https://media.licdn.com/dms/image/)...",
  "skills": ["Python", "FastAPI", "Data Structures"],
  "experience": [
    {
      "company": "EPAM Systems",
      "title": "Junior Software Automation Engineer",
      "location": "Hyderabad, Telangana, India"
    }
  ],
  "education": [...],
  "certifications": [...]
}
```

🧠 Engineering Approach

* The requirements explicitly prohibited the use of headless browsers (like Selenium or Playwright) for scraping. To achieve a purely network-driven solution, I reverse-engineered the frontend hydration process of the LinkedIn web application:

* **Endpoint Discovery**: By analyzing network traffic via Developer Tools, I bypassed the deprecated /profileView and GraphQL endpoints, identifying the modern, data-rich Voyager Dash endpoint (/voyager/api/identity/dash/profiles).

* **Session Mimicry**: To successfully authenticate programmatic requests, the API injects standard browser headers (User-Agent, Accept), attaches active session cookies (li_at, JSESSIONID), dynamically extracts the CSRF token from the JSESSIONID, and applies the mandatory x-restli-protocol-version: 2.0.0 header required by LinkedIn's internal microservices.

Graph Flattening: The Voyager API returns a highly normalized, deeply nested JSON graph (often 1000+ lines). I utilized Pydantic models to safely parse, filter, and flatten this unstructured graph into a clean, strictly-typed API contract.

💻 Local Setup Instructions
Clone the repository:

```
git clone [https://github.com/adityachavhan01/linkedin-api-wrapper.git](https://github.com/yourusername/linkedin-api-wrapper.git)
cd linkedin-api-wrapper
Create and activate a virtual environment:
```

```
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
Install dependencies:
```

```
pip install -r requirements.txt
```
Configure Secrets:

* Create a .env file in the root directory.

* Log into LinkedIn in your browser, 
  open [Developer Tools -> Application -> Cookies]
* Extract your current **li_at** and **JSESSIONID** values and add them to the .env file:

Code snippet
```
LI_AT=your_li_at_cookie_value
JSESSIONID="your_jsessionid_cookie_value"
```
Note: The .env file is included in .gitignore to prevent credential leakage.

***Run the development server:***

```uvicorn main:app --reload```

```
⚠️ Known Limitations & Architectural Solutions
Because this project relies on reverse-engineered, undocumented internal APIs, it faces several inherent limitations. Below are the limitations and how this system would be architected to handle them in a production environment.

1. Session Expiry (Auth 302 Redirects)
   Limitation: The li_at and JSESSIONID cookies eventually expire or get invalidated by LinkedIn, causing the API to fail with a 302 Found redirect. Currently, this requires manual rotation of the .env variables.

Production Solution (The Cookie Pool): Implement a Redis-backed credential pool. The FastAPI server would fetch the active cookie from Redis. If a request returns a 302 or 401, the application flags that credential as 'dead' in the database, seamlessly grabs the next valid credential pair from the pool, and retries the request without dropping the user's connection. A background cron job (using Playwright) would periodically log into burner accounts to refresh the pool.

2. Rate Limiting & Account Restrictions
   Limitation: Aggressively scraping data using a single account/IP address will trigger LinkedIn's automated anti-bot security, resulting in account restrictions or IP bans.

Production Solution: Integrate a rotating residential proxy network (e.g., BrightData or Oxylabs) via the HTTPX client to distribute requests across thousands of distinct IPs. Additionally, implement a Rate Limiter (like slowapi) on the FastAPI routes to prevent abuse from end-users.

3. API Schema Volatility
   Limitation: Undocumented APIs are subject to change without notice. If LinkedIn alters the JSON structure of the Voyager response, the parsing logic will break.

Production Solution: The current implementation uses Pydantic's Optional typing and .get() methods with fallback defaults to ensure the API degrades gracefully rather than throwing 500 Internal Server Errors. In a production setting, I would implement anomaly detection logging (via Sentry or Datadog) to alert developers immediately if specific fields start consistently returning null.
```




