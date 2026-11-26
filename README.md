
<div align="center">

# D O X R I N E

### B2B Export Commerce & Business Intelligence Platform

**Carry better. Leave less behind.**

A full-stack digital platform combining sustainable export commerce, intelligent business discovery, automated lead generation and centralized business operations.

<br>

[![VISIT LIVE WEBSITE](https://img.shields.io/badge/VISIT_LIVE_WEBSITE-DOXRINE.COM-214D38?style=for-the-badge&logo=googlechrome&logoColor=white)](https://doxrine.com/)

**[www.doxrine.com](https://doxrine.com/)**

<br>

![PHP](https://img.shields.io/badge/PHP-Backend-777BB4?style=flat-square&logo=php&logoColor=white)
![Python](https://img.shields.io/badge/Python-Discovery_Engine-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-Geospatial_Data-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-Web_Crawling-43853D?style=flat-square)
![OAuth](https://img.shields.io/badge/Google-OAuth_2.0-4285F4?style=flat-square&logo=google&logoColor=white)

![Status](https://img.shields.io/badge/Status-Live_Production-2EA44F?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Multi_Service-214D38?style=flat-square)
![Source](https://img.shields.io/badge/Source_Code-Private-555555?style=flat-square)

<br>

[Business Finder](#01--business-intelligence-engine) ·
[Engineering Challenges](#02--engineering-challenges) ·
[Customer Experience](#03--customer-experience) ·
[Admin Workspace](#04--admin-workspace) ·
[Architecture](#05--system-architecture)

<br>

<a href="https://doxrine.com/">
  <img src="screenshots/01-home.png" alt="DOXRINE Live Website" width="100%" />
</a>

<sub>Click the preview to explore the live platform.</sub>

</div>

---

## Project Overview

DOXRINE is a full-stack B2B export commerce platform designed around Bangladesh-made jute products and international wholesale business operations.

Beyond a traditional product catalogue, the platform integrates an intelligent business discovery engine, automated market research, dynamic wholesale pricing, customer communication and internal team collaboration.

The objective was not simply to build a website, but to develop a connected digital business ecosystem.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Export Commerce</h3>
      Interactive product discovery, wholesale pricing, shipping preferences and structured quotation workflows.
    </td>
    <td width="50%" valign="top">
      <h3>Business Intelligence</h3>
      Automated geographic business discovery, website resolution and public business contact enrichment.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Business Operations</h3>
      Centralized administration, dynamic content management, employee permissions and enquiry management.
    </td>
    <td width="50%" valign="top">
      <h3>Communication</h3>
      Custom customer support messaging, internal team collaboration and email notifications.
    </td>
  </tr>
</table>

---

## 01 · Business Intelligence Engine

<div align="center">

### DOXRINE Business Finder

**One city name. An automated business discovery pipeline.**

![Geospatial Discovery](https://img.shields.io/badge/Geospatial-Discovery-214D38?style=flat-square)
![Intelligent Search](https://img.shields.io/badge/Intelligent-Website_Matching-214D38?style=flat-square)
![Concurrent Processing](https://img.shields.io/badge/Concurrent-Processing-214D38?style=flat-square)
![Smart Crawling](https://img.shields.io/badge/Smart-Web_Crawling-214D38?style=flat-square)

</div>

### The Problem

For an export-oriented business, identifying potential international buyers is a critical but time-consuming process.

Finding businesses manually requires searching individual companies, locating their official websites, visiting multiple pages, collecting contact information and organizing everything into a usable spreadsheet.

This becomes increasingly inefficient when working with hundreds or thousands of businesses across different cities.

### The Solution

I developed a dedicated Python-based business intelligence engine that transforms a geographical location into a structured business lead sheet.

Instead of depending entirely on manual research or expensive third-party lead databases, the engine combines open geographic data, intelligent website matching, targeted web crawling and concurrent data processing.

<div align="center">

<table>
  <tr>
    <td align="center">
      <img src="screenshots/11-business-finder.jpg" alt="DOXRINE Business Intelligence Dashboard" width="85%" />
      <br>
      <b>Business Finder & Collaborative Lead Management</b>
      <br>
      <sub>Internal market discovery and business contact enrichment workspace</sub>
    </td>
  </tr>
</table>

</div>

### Discovery Pipeline

```mermaid
flowchart TD
    A[Enter City Name] --> B[Nominatim Geocoding]
    B --> C[Resolve Geographic Boundary]
    C --> D[Overpass API]
    D --> E[Discover Mapped Businesses]
    E --> F[(SQLite Storage)]
    F --> G{Website Available?}
    G -->|Yes| H[Targeted Contact Crawling]
    G -->|No| I[Search-Based Website Discovery]
    I --> J[Candidate Scoring and Verification]
    J --> H
    H --> K[Email and Phone Extraction]
    K --> L[Contact Ranking and Normalization]
    L --> M[Deduplication and Data Merging]
    M --> N[Shared Business Lead Sheet]
    N --> O[XLSX Export]
```

### Data Enrichment

The pipeline collects and organizes available business information into a structured format.

| Field | Purpose |
| :--- | :--- |
| City | Target market identification |
| Business Name | Company or establishment identification |
| Category | Business classification |
| Website | Candidate official business domain |
| Email | Publicly listed business email |
| Phone | Available business contact number |
| Crawl Status | Contact enrichment progress |

The resulting records can be reviewed, edited, filtered and exported through a shared spreadsheet-style workspace.

### Recorded Dataset Snapshot

<div align="center">

<table>
  <tr>
    <td width="33%" align="center">
      <h1>1,351</h1>
      <b>Business Leads</b>
    </td>
    <td width="33%" align="center">
      <h1>298</h1>
      <b>Resolved Websites</b>
    </td>
    <td width="33%" align="center">
      <h1>96</h1>
      <b>Email Records</b>
    </td>
  </tr>
</table>

<sub>Recorded workspace snapshot shown in the project demonstration. These figures are not accuracy benchmarks or guaranteed discovery results.</sub>

</div>

---

## 02 · Engineering Challenges

Building the Business Finder introduced several engineering challenges involving external APIs, incomplete data, website ambiguity, crawling efficiency and concurrent processing.

### Challenge 01 — Discovering Businesses at City Scale

**Problem:** Manually searching for businesses across an entire city is neither efficient nor scalable.

**Implementation:**

- Nominatim converts city names into geographic boundaries.
- OpenStreetMap provides publicly mapped business information.
- Overpass API retrieves businesses within the selected geographical area.
- Bounding-box queries provide an alternative when administrative-area queries fail.

```mermaid
flowchart LR
    A[City Name] --> B[Nominatim]
    B --> C[Geographic Area]
    C --> D[Overpass Query]
    D --> E[Business Records]
    D -->|Failure| F[Bounding Box Fallback]
    F --> E
```

This creates a repeatable geographical business discovery workflow without requiring individual company searches.

---

### Challenge 02 — Finding the Correct Official Website

**Problem:** Many mapped businesses do not contain website information. A normal web search can return directories, social media profiles or unrelated companies with similar names.

**Implementation:**

A heuristic website resolution system was developed using multiple relevance signals:

- Business name similarity
- Domain-name matching
- Geographic relevance
- Search result titles and descriptions
- Business name verification against candidate websites
- Filtering unsuitable website categories
- Minimum relevance-score acceptance

Python's `SequenceMatcher` contributes to the similarity evaluation.

```mermaid
flowchart LR
    A[Business Name and City] --> B[Search Candidates]
    B --> C[Domain Filtering]
    C --> D[Similarity Scoring]
    D --> E[Candidate Website Verification]
    E --> F{Acceptable Score?}
    F -->|Yes| G[Selected Website]
    F -->|No| H[Unresolved Website]
```

Instead of blindly selecting the first search result, the engine evaluates multiple candidates before accepting a potential business website.

---

### Challenge 03 — Avoiding Unnecessary Website Crawling

**Problem:** Crawling an entire website just to find an email address or phone number creates unnecessary network requests, processing delays and resource consumption.

**Implementation:**

Two configurable contact discovery modes were introduced.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Smart Fast Mode</h3>
      <ul>
        <li>Homepage inspection</li>
        <li>Prioritized contact-related pages</li>
        <li>Configurable page limits</li>
        <li>Early termination when both contact types are found</li>
        <li>Reduced unnecessary requests</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Deep Scan Mode</h3>
      <ul>
        <li>Bounded internal link traversal</li>
        <li>XML sitemap discovery</li>
        <li>Priority-based page selection</li>
        <li>Duplicate URL prevention</li>
        <li>Expanded contact discovery coverage</li>
      </ul>
    </td>
  </tr>
</table>

The crawler uses Requests, BeautifulSoup and regular expressions to identify publicly available contact information.

Additional ranking logic prioritizes relevant business email addresses, including addresses associated with the candidate website's domain.

---

### Challenge 04 — Parallel Processing Without Overloading Services

**Problem:** Processing every business sequentially introduces unnecessary delays. However, unrestricted parallel requests can overload external services.

**Implementation:**

Python's `ThreadPoolExecutor` was used to introduce controlled concurrency.

The pipeline separates businesses into two processing groups.

```mermaid
flowchart TD
    A[Business Batch] --> B{Website Available?}
    B -->|Yes| C[Known Website Queue]
    B -->|No| D[Website Discovery Queue]
    C --> E[Concurrent Contact Crawling]
    D --> F[Limited Search Workers]
    F --> G[Resolve and Crawl]
    E --> H[Merge Results]
    G --> H
    H --> I[Update SQLite]
```

| Processing Group | Implemented Strategy |
| :--- | :--- |
| Known websites | Concurrent contact crawling |
| Missing websites | Restricted concurrent website search |
| Previously enriched records | Skip redundant processing |
| Failed requests | Preserve existing information and record failure status |

The enrichment pipeline supports configurable concurrency, capped at 16 workers, while missing-website searches use up to three concurrent workers.

This balances throughput with external-service constraints.

---

### Challenge 05 — Handling API Failures and Rate Limits

External geographic and search services can become temporarily unavailable, overloaded or rate-limited.

The engine implements:

- HTTP request retry mechanisms
- Retry-After header handling
- Endpoint cooldown management
- Alternative Overpass endpoints
- Geographic bounding-box fallback
- Request timeouts
- Individual record-level error handling

Rather than terminating an entire batch when one business fails, the enrichment pipeline preserves existing information and records the processing status.

---

### Challenge 06 — Maintaining Structured and Persistent Data

Discovering information is only useful when the results can be organized, updated and reused.

The engine uses SQLite to persist discovered businesses and enrichment states.

Key engineering decisions include:

- Composite identifiers for geographic business records
- SQLite Write-Ahead Logging (WAL)
- Normalized business information
- Duplicate email and phone prevention
- Existing-contact merging
- Persistent enrichment status
- Shared lead-sheet synchronization

The PHP workspace provides a spreadsheet-style interface where authorized staff can manage records, add information and export business leads as XLSX documents.

---

### Challenge 07 — Connecting PHP with a Python Processing Engine

**Problem:** Geographic discovery and website crawling can be long-running operations that should not block normal website navigation.

**Implementation:**

Instead of placing the complete discovery pipeline inside PHP, a separate Python HTTP service was developed.

The website communicates with the engine using job-based API requests.

```mermaid
sequenceDiagram
    participant U as Staff Interface
    participant P as PHP Application
    participant F as Python Finder API
    participant W as Background Job
    participant D as SQLite

    U->>P: Submit City Search
    P->>F: Create Discovery Job
    F-->>P: Return Job ID
    F->>W: Start Processing
    W->>D: Store Results
    loop Progress Polling
        U->>P: Request Progress
        P->>F: Check Job Status
        F-->>P: Progress and Status
        P-->>U: Update Interface
    end
    W-->>F: Processing Complete
    F-->>P: Discovery Results
    P-->>U: Display Business Records
```

This architecture separates the data-intensive discovery workflow from the main commerce application.

> The Business Finder combines intelligent automation, heuristic ranking, search and deterministic data processing. It does not depend on a trained machine-learning model or an LLM API.

---

## 03 · Customer Experience

<div align="center">

### Public Export Storefront

A product-focused experience designed for international wholesale buyers.

[![EXPLORE STOREFRONT](https://img.shields.io/badge/Explore_Storefront-DOXRINE.COM-214D38?style=for-the-badge)](https://doxrine.com/)

</div>

### Product Discovery

<table width="100%">
  <tr>
    <td colspan="2" align="center">
      <a href="https://doxrine.com/">
        <img src="screenshots/01-home.png" alt="DOXRINE Homepage" width="100%" />
      </a>
      <br>
      <b>Interactive Homepage & Product Showcase</b>
      <br>
      <sub>Modern typography, immersive product carousel and nature-inspired design.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/02-collection.png" alt="Product Collection" width="100%" />
      <br>
      <b>Product Collection</b>
      <br>
      <sub>Curated jute product presentation.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/04-catalog.png" alt="Product Catalogue" width="100%" />
      <br>
      <b>Searchable Product Catalogue</b>
      <br>
      <sub>Search, category filtering and price-based sorting.</sub>
    </td>
  </tr>
</table>

---

### Dynamic Wholesale Pricing Engine

Traditional fixed-price shopping systems are not always suitable for international wholesale operations.

DOXRINE incorporates an interactive estimation engine that considers product size, quantity, shipping method and predefined volume-based pricing tiers.

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/03-quick-estimate.png" alt="Quick Wholesale Estimator" width="100%" />
      <br>
      <b>Quick Price Estimator</b>
      <br>
      <sub>Quantity selection and instant volume-based estimates.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/05-pricing.png" alt="Advanced Wholesale Pricing" width="100%" />
      <br>
      <b>Advanced Pricing Workspace</b>
      <br>
      <sub>Air and sea shipping selection with dynamic pricing.</sub>
    </td>
  </tr>
</table>

```mermaid
flowchart LR
    A[Product Size] --> D[Pricing Engine]
    B[Order Quantity] --> D
    C[Shipping Route] --> D
    D --> E[MOQ Validation]
    E --> F[Volume Tier Matching]
    F --> G[Unit Price]
    G --> H[Estimated Order Total]
    H --> I[Quotation Workflow]
```

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Dynamic Price Calculation</h3>
      Automatic unit-price selection according to quantity and configured pricing tiers.
    </td>
    <td width="50%" valign="top">
      <h3>Shipping-Based Rules</h3>
      Separate minimum order requirements and pricing configurations for air and sea routes.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Volume Discount Guidance</h3>
      Buyers can identify the next quantity threshold and corresponding unit price.
    </td>
    <td width="50%" valign="top">
      <h3>Instant Estimation</h3>
      Interactive quantity controls provide immediate indicative product-cost estimates.
    </td>
  </tr>
</table>

Freight, duties and packaging may be quoted separately.

---

### Authentication & Customer Support

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/06-authentication.png" alt="Authentication Interface" width="100%" />
      <br>
      <b>Authentication Experience</b>
      <br>
      <sub>Account access with Google sign-in integration.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/07-customer-chat.png" alt="Live Customer Chat" width="100%" />
      <br>
      <b>Custom Live Chat</b>
      <br>
      <sub>Direct communication between customers and business staff.</sub>
    </td>
  </tr>
</table>

The customer interface includes:

- Interactive product galleries
- Product search and filtering
- Wholesale quotation requests
- Dynamic volume-based pricing
- Account registration and authentication
- Google OAuth integration
- Customer-to-staff messaging
- Online and offline support indicators
- Responsive layouts and adaptive interfaces

---

## 04 · Admin Workspace

<div align="center">

### Website Control Centre

A centralized operational environment for managing the platform without directly modifying application source code.

</div>

### Dynamic Content Management

<table width="100%">
  <tr>
    <td colspan="2" align="center">
      <img src="screenshots/08-homepage-cms.png" alt="Homepage Content Management System" width="100%" />
      <br>
      <b>Homepage Content Management System</b>
      <br>
      <sub>Manage showcase images, website content and branding directly from the administrative interface.</sub>
    </td>
  </tr>
</table>

### Business Communication

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/09-team-communication.png" alt="Internal Team Communication" width="100%" />
      <br>
      <b>Internal Team Communication</b>
      <br>
      <sub>Staff messaging, notifications and file attachments.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/10-admin-customer-chat.png" alt="Customer Support Inbox" width="100%" />
      <br>
      <b>Customer Support Inbox</b>
      <br>
      <sub>Centralized customer conversation management.</sub>
    </td>
  </tr>
</table>

### Administrative Modules

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <h3>Content</h3>
      Homepage CMS<br>
      Product sections<br>
      Showcase images<br>
      Branding
    </td>
    <td width="33%" valign="top">
      <h3>Commerce</h3>
      Product management<br>
      Pricing configuration<br>
      Order management<br>
      Enquiries
    </td>
    <td width="33%" valign="top">
      <h3>Communication</h3>
      Customer support<br>
      Internal team chat<br>
      Notifications<br>
      File attachments
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>Intelligence</h3>
      Business discovery<br>
      Website resolution<br>
      Contact enrichment<br>
      Lead management
    </td>
    <td width="33%" valign="top">
      <h3>Team Management</h3>
      Employee accounts<br>
      Member management<br>
      Role-based permissions<br>
      Access management
    </td>
    <td width="33%" valign="top">
      <h3>Documents</h3>
      Business lead sheets<br>
      XLSX export<br>
      Order PDF documents<br>
      Administrative reports
    </td>
  </tr>
</table>

---

### Custom Dual Communication System

Rather than relying entirely on external messaging platforms, two separate communication workflows were developed.

```mermaid
flowchart TD
    A[Communication System] --> B[Customer Support]
    A --> C[Internal Staff Communication]
    B --> D[Public Chat Widget]
    D --> E[Customer Conversations]
    E --> F[Admin Support Inbox]
    C --> G[Employee Workspace]
    G --> H[Team Messaging]
    H --> I[Notifications and Attachments]
```

| Customer Communication | Internal Communication |
| :--- | :--- |
| Customer-to-staff messaging | Staff-to-staff messaging |
| Online/offline status | Internal notifications |
| Conversation management | Shared communication workspace |
| Periodic message synchronization | File and document attachments |
| Centralized support inbox | Permission-based access |

Both systems are integrated into the application's operational workspace.

---

## 05 · System Architecture

DOXRINE follows a modular, multi-service architecture that separates business operations from data-intensive discovery tasks.

```mermaid
flowchart TD
    A[Customer Storefront] --> D[PHP Application]
    B[Admin Dashboard] --> D
    C[Employee Workspace] --> D

    D --> E[Authentication and Authorization]
    D --> F[Product and Pricing Services]
    D --> G[Content Management]
    D --> H[Communication Services]
    D --> I[Order and Notification Services]
    D --> J[Business Finder Client]

    E --> K[(JSON Data Store)]
    F --> K
    G --> K
    H --> K
    I --> K

    J --> L[Python HTTP Service]
    L --> M[Geospatial Discovery]
    L --> N[Website Resolution]
    L --> O[Contact Crawling]

    M --> P[OpenStreetMap / Overpass]
    N --> Q[Search Services]
    O --> R[Public Business Websites]

    M --> S[(SQLite Database)]
    N --> S
    O --> S

    S --> T[Business Lead Sheet]
    T --> U[XLSX Export]

    I --> V[SMTP Notifications]
```

### Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| UI/UX | Glassmorphism, responsive layouts, interactive animations |
| Main Backend | PHP |
| Discovery Engine | Python |
| Application Architecture | Modular Core, Domain, Service and UI layers |
| Main Persistence | JSON storage with write locking |
| Finder Database | SQLite with WAL |
| Geographic Data | OpenStreetMap |
| Geocoding | Nominatim API |
| Business Discovery | Overpass API |
| Website Search | DDGS |
| Relevance Matching | SequenceMatcher, heuristic scoring |
| Web Crawling | Requests, BeautifulSoup4 |
| Data Extraction | Regular expressions, HTML parsing |
| Concurrency | ThreadPoolExecutor |
| Inter-Service Communication | HTTP API, JSON, background jobs |
| Authentication | PHP sessions, Google OAuth 2.0 |
| Email Notifications | Custom SMTP transport |
| Document Generation | Native PHP PDF and XLSX generation |
| Version Control | Git & GitHub |

---

## 06 · Authentication & Security

The application includes security mechanisms across customer accounts, employee workspaces and administrative operations.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Identity Management</h3>
      Google OAuth integration, identity-token validation, password hashing and session-based authentication.
    </td>
    <td width="50%" valign="top">
      <h3>Authorization</h3>
      Separate administrator, employee and member roles with permission-based access.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Request Protection</h3>
      CSRF validation, authentication throttling and server-side input handling.
    </td>
    <td width="50%" valign="top">
      <h3>Data Protection</h3>
      Separation of private configuration, runtime data and authorized application resources.
    </td>
  </tr>
</table>

Google is the implemented social authentication provider. Other social login buttons shown in the interface are reserved UI placeholders.

---

## 07 · Project Highlights

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>Intelligent Business Discovery</h3>
      Geographic market research and automated business lead enrichment.
    </td>
    <td width="50%" valign="top">
      <h3>Smart Web Crawling</h3>
      Prioritized contact discovery without indiscriminately crawling complete websites.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Multi-Service Architecture</h3>
      PHP commerce application integrated with an independent Python processing engine.
    </td>
    <td width="50%" valign="top">
      <h3>Dynamic Wholesale Pricing</h3>
      Quantity-sensitive product estimates and shipping-based pricing rules.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Custom Communication</h3>
      Independent customer support and internal staff collaboration systems.
    </td>
    <td width="50%" valign="top">
      <h3>Operational Automation</h3>
      Persistent lead management, document generation and spreadsheet export.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Fault-Tolerant Processing</h3>
      API retries, fallback strategies, controlled concurrency and record-level error handling.
    </td>
    <td width="50%" valign="top">
      <h3>Dynamic Administration</h3>
      Centralized content, products, pricing, branding and team management.
    </td>
  </tr>
</table>

---

## 08 · Engineering Philosophy

This project was developed around practical business and engineering requirements:

- Reduce repetitive manual business research through automation.
- Avoid unnecessary network and computational overhead.
- Use open data sources where practical.
- Separate long-running processing from the commerce application.
- Preserve existing information when external services fail.
- Create reusable and maintainable business services.
- Keep complex administrative workflows accessible through intuitive interfaces.

DOXRINE represents the intersection of full-stack development, business intelligence, geospatial data processing, web automation and digital commerce.

---

## 09 · Project Access & Limitations

This repository is a public technical case study and visual showcase of the DOXRINE platform.

The application source code, internal business records, private configuration and administrative resources are maintained separately.

The Business Finder is intended for authorized internal market research. Its results depend on geographic data coverage, external service availability and publicly accessible website information. Discovered contacts require verification and responsible use.

The inspected payment implementation contains sandbox functionality and should not be interpreted as a completed live payment gateway integration.

Administrative services and internal business intelligence tools are not publicly accessible.

| Resource | Availability |
| :--- | :--- |
| Live Website | [doxrine.com](https://doxrine.com/) |
| Technical Showcase | Public |
| Application Source Code | Private |
| Business Finder Engine | Restricted |
| Administrative Workspace | Restricted |
| Internal Business Records | Confidential |

---

<div align="center">

## Experience DOXRINE

**Natural Jute. Modern Retail. Intelligent Business.**

<a href="https://doxrine.com/">
  <img src="screenshots/01-home.png" alt="Explore DOXRINE" width="85%" />
</a>

<br><br>

[![VISIT DOXRINE](https://img.shields.io/badge/VISIT_LIVE_WEBSITE-DOXRINE.COM-214D38?style=for-the-badge&logo=googlechrome&logoColor=white)](https://doxrine.com/)

<br>

**Designed. Engineered. Developed.**

Full-Stack Development · Business Intelligence · Web Automation

Developed by **Arafat Rahman Lisan**

[![GitHub](https://img.shields.io/badge/GitHub-Arafat_Rahman_Lisan-181717?style=flat-square&logo=github)](https://github.com/arafat-rahman-lisan)

© 2026 DOXRINE

</div>
