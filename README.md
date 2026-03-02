# Autonomous E2E Test Skill

## Introduction & Purpose

**autonomous-e2e-test** is a state-of-the-art, AI-driven exploratory and feature-based testing skill. It provides an ultimate autonomous End-to-End (E2E) QA experience. By either following a provided Product Specification Document (PSD.md) or performing a generic exploratory crawl of a website, this skill uncovers functional, performance, and accessibility issues.

## ⚠️ Prerequisites: Playwright MCP

**CRITICAL REQUIREMENT:** This skill heavily relies on the [Playwright Model Context Protocol (MCP)](https://github.com/mcp-community/playwright-mcp).
For this skill to function, **the Playwright MCP server must be installed and active** in your environment. The skill uses advanced Playwright capabilities like `browser.route`, `browser.saveStorageState`, `browser.evaluate`, and DOM interaction to perform its tasks. Without the Playwright MCP, the skill will fail to execute.

## Features (V4.1)

This skill goes beyond simple navigation. It provides true enterprise-grade testing features:

*   **Auth State Management:** If credentials are provided, it logs in once, saves the authentication state (`auth.json`), and reuses it for all subsequent tests, saving time and resources.
*   **Destructive Form Testing & Payload Mocking:** Safely tests forms with destructive edge-cases (XSS, SQL Injection strings). Important: It captures these outgoing requests and mocks a `400 Bad Request` instead of actually sending dangerous payloads to the backend, preserving database integrity.
*   **Soft Assertions & Error Aggregation:** It parses Console and Network logs intelligently. Instead of failing the entire test immediately at the first JS error, it aggregates the errors (e.g., `Failed (3 Errors: 1 Network, 2 JS)`) so you see all issues at once.
*   **Advanced SPA Wait Tracking:** Standard `networkidle` is often not enough for Single Page Applications. The skill automatically waits for common CSS transitions and loading spinners (`.loading`, `.spinner`, `[aria-busy="true"]`) to disappear before interacting.
*   **Flaky Test Analysis:** Automatically retries failing execution steps up to 2 times to distinguish between temporary network glitches and reliable bugs.
*   **Performance Metrics (Web Vitals):** Calculates and reports the precise `Load Time` and `TTFB` (Time to First Byte) in seconds for every page and form submission.
*   **Device Emulation:** Choose between `Desktop` and `Mobile` testing environments. The skill automatically adjusts the viewport size, user agent, and touch settings.
*   **Accessibility (A11y) Scanning (Optional):** Optional simulation flag for tracking accessibility status on pages and forms.

## Configuration & How to Run

When triggering the skill, you will be prompted to provide:

1.  **Enter base URL:** The starting point of your application (e.g., `https://localhost:3000`).
2.  **Enter test user email (optional):** For authentication.
3.  **Enter test user password (optional):** For authentication.
4.  **Enter path to PSD.md (optional):** Provide the path to a requirements document. If provided, the skill tests specific features mentioned. If left blank, it switches to exploratory generic crawling.
5.  **Run headless? (true/false):** Default is true. Set to false if you want to watch the browser actions live.
6.  **Select device emulation (desktop/mobile):** Default is desktop.
7.  **Enable Accessibility (A11y) scanning? (true/false):** Default is false.

## Output & Reports

The skill generates its artifacts inside the `autonomous-e2e-test-results` directory:

*   **`screenshots/`**: Visual proof of every step (home page, feature forms, errors).
*   **`qa_report.md`**: Detailed step-by-step logs, performance metrics, and the list of errors found on each page/form.
*   **`qa_summary.md`**: A clean, highly readable Markdown table summarizing the overall status (`Feature | Result | Performance | 5xx | 4xx | Screenshot`).

---