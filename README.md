
<div align="center">

# D O X R I N E

### B2B Export Commerce & Business Intelligence Platform

**Carry better. Leave less behind.**

A full-stack digital business ecosystem combining export commerce, intelligent business discovery, automated lead generation and centralized business operations.

<br>

[![VISIT LIVE WEBSITE](https://img.shields.io/badge/VISIT_LIVE_WEBSITE-DOXRINE.COM-214D38?style=for-the-badge&logo=googlechrome&logoColor=white)](https://doxrine.com/)

**[DOXRINE.COM](https://doxrine.com/)**

<br>

![PHP](https://img.shields.io/badge/PHP-Backend-777BB4?style=flat-square&logo=php&logoColor=white)
![Python](https://img.shields.io/badge/Python-Intelligence_Engine-3776AB?style=flat-square&logo=python&logoColor=white)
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

<sub>Click the preview to experience the live website.</sub>

</div>

---

## Project Overview

DOXRINE is a full-stack B2B export commerce and business intelligence platform designed around Bangladesh-made jute products and international wholesale business operations.

Rather than developing a conventional product catalogue, the project integrates automated market research, dynamic wholesale pricing, customer communication, intelligent web crawling and internal business management into a single connected ecosystem.

The primary objective was to solve real-world business problems through software engineering and intelligent automation.

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🌍 Export Commerce</h3>
      Interactive product discovery, wholesale pricing, shipping preferences and structured quotation workflows.
    </td>
    <td width="50%" valign="top">
      <h3>🧠 Business Intelligence</h3>
      Automated geographical business discovery, website resolution and business contact enrichment.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚙️ Business Operations</h3>
      Centralized administration, dynamic content management, employee permissions and enquiry management.
    </td>
    <td width="50%" valign="top">
      <h3>💬 Communication</h3>
      Custom customer support messaging, internal team collaboration and email notifications.
    </td>
  </tr>
</table>

---

## 01 · Business Intelligence Engine

<div align="center">

### DOXRINE Business Finder

**Find businesses. Discover websites. Extract contacts. Build the lead sheet.**

One city name initiates an automated market discovery and contact enrichment pipeline.

<br>

![Discovery](https://img.shields.io/badge/Geospatial-Discovery-214D38?style=for-the-badge)
![Search](https://img.shields.io/badge/Intelligent-Search-214D38?style=for-the-badge)
![Crawling](https://img.shields.io/badge/Smart-Crawling-214D38?style=for-the-badge)

</div>

### The Problem

For an export-oriented business, identifying potential international buyers is one of the most important but time-consuming operations.

Consider the process of discovering potential buyers in Berlin, London or Amsterdam.

A traditional manual workflow requires:

- Searching for businesses individually.
- Identifying their official websites.
- Visiting multiple website pages.
- Finding publicly available email addresses and phone numbers.
- Organizing collected information into spreadsheets.
- Removing duplicate and irrelevant records.

When scaled to hundreds or thousands of businesses, this becomes inefficient and difficult to maintain.

### The Solution

I developed a dedicated Python-based business discovery and contact enrichment engine integrated directly into DOXRINE's administrative workspace.

The system combines open geographical data, intelligent website matching, targeted web crawling, concurrent processing and persistent data storage.

Instead of manually searching for every business, an authorized user can enter a city name and initiate the discovery workflow.

<div align="center">

<table width="100%">
  <tr>
    <td align="center">
      <img src="screenshots/Screenshot%202026-11-27%20010826.png" alt="DOXRINE Business Finder Dashboard" width="100%" />
      <br>
      <b>DOXRINE Business Intelligence Dashboard</b>
      <br>
      <sub>Automated business discovery, contact enrichment and collaborative lead management.</sub>
    </td>
  </tr>
</table>

</div>

### Recorded Workspace Snapshot

<div align="center">

<table width="100%">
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

<sub>Recorded figures from the demonstrated workspace, not independently validated accuracy or performance benchmarks.</sub>

</div>

### Business Discovery Pipeline

```mermaid
flowchart TD
    A[Enter City Name] --> B[Nominatim Geocoding]
    B --> C[Resolve Geographic Boundary]
    C --> D[Overpass API]
    D --> E[Discover Mapped Businesses]
    E --> F[(SQLite Storage)]

    F --> G{Website Available?}

    G -->|Yes| H[Targeted Web Crawling]
    G -->|No| I[Search-Based Website Discovery]

    I --> J[Candidate Scoring]
    J --> K[Website Verification]
    K --> H

    H --> L[Email and Phone Extraction]
    L --> M[Contact Ranking]
    M --> N[Normalization and Deduplication]
    N --> O[Shared Business Lead Sheet]
    O --> P[XLSX Export]
```

### Collected Information

| Data Field | Description |
| :--- | :--- |
| City | Target geographical market |
| Business Name | Identified company or establishment |
| Category | Business classification |
| Website | Candidate official business domain |
| Email | Publicly available business email address |
| Phone | Available business contact number |
| Enrichment Status | Current discovery and processing status |

The discovered records are organized into a shared spreadsheet-style workspace, allowing authorized staff to review, modify, search and export business leads.

---

## 02 · Engineering Challenges

The Business Finder was not simply a web scraping project.

It required solving multiple interconnected engineering problems involving geographic data retrieval, search relevance, network limitations, processing efficiency, persistent storage and inter-service communication.

---

### Challenge 01 — Discovering Businesses at City Scale

**Problem**

How can thousands of businesses be discovered within a geographical region without manually searching for them one by one?

**Solution**

A geographical discovery pipeline was implemented using:

- OpenStreetMap as the geographic data source.
- Nominatim for city-name geocoding.
- Overpass API for geographically constrained business queries.
- Administrative boundaries for targeted discovery.
- Bounding-box queries as an alternative discovery strategy.

```mermaid
flowchart LR
    A[City Name] --> B[Nominatim]
    B --> C[Geographic Boundary]
    C --> D[Overpass API]
    D --> E[Business Records]
    D -->|Query Failure| F[Bounding Box Fallback]
    F --> E
```

This enables repeatable market discovery using a single geographical input.

---

### Challenge 02 — Identifying the Correct Business Website

**Problem**

Many geographically discovered businesses do not provide website information.

A simple search can return social media profiles, directories, unrelated businesses or companies with similar names.

Selecting the first result is not a reliable solution.

**Solution**

An intelligent heuristic website resolution system was implemented.

The system evaluates website candidates using multiple relevance signals.

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>Candidate Discovery</h3>
      Business-name search<br>
      City-based search queries<br>
      DDGS search results<br>
      Candidate domain extraction
    </td>
    <td width="50%" valign="top">
      <h3>Relevance Evaluation</h3>
      Business-name similarity<br>
      Domain-name matching<br>
      Geographic relevance<br>
      Search title and description matching
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Candidate Filtering</h3>
      Unsuitable domain filtering<br>
      Directory exclusion<br>
      Social platform filtering<br>
      Duplicate candidate removal
    </td>
    <td width="50%" valign="top">
      <h3>Website Verification</h3>
      Candidate website inspection<br>
      Business identity matching<br>
      Minimum relevance thresholds<br>
      Unresolved-result handling
    </td>
  </tr>
</table>

Python's `SequenceMatcher` contributes to the similarity-based evaluation.

```mermaid
flowchart LR
    A[Business Name and City] --> B[Search Results]
    B --> C[Domain Filtering]
    C --> D[Similarity Scoring]
    D --> E[Website Inspection]
    E --> F{Acceptable Relevance?}
    F -->|Yes| G[Selected Website]
    F -->|No| H[Unresolved Result]
```

The goal is to select a relevant business website rather than blindly accepting arbitrary search results.

---

### Challenge 03 — Intelligent Crawling Instead of Crawling Everything

**Problem**

Is crawling an entire website really necessary just to find an email address or phone number?

A complete crawl creates unnecessary network requests, longer execution times and increased processing overhead.

**Solution**

A priority-based contact discovery strategy was implemented with two configurable crawling modes.

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Smart Fast Mode</h3>
      <ul>
        <li>Homepage inspection</li>
        <li>Prioritized contact-related pages</li>
        <li>Configurable page limits</li>
        <li>Early termination when contact requirements are satisfied</li>
        <li>Reduced unnecessary network requests</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🔍 Deep Scan Mode</h3>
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

```mermaid
flowchart TD
    A[Business Website] --> B[Inspect Homepage]
    B --> C[Extract Available Contacts]
    C --> D{Required Contacts Found?}
    D -->|Yes| E[Save Results]
    D -->|No| F[Identify Relevant Internal Links]
    F --> G[Prioritize Contact Pages]
    G --> H[Bounded Page Crawling]
    H --> I[Extract and Rank Contacts]
    I --> E
```

The implementation uses Requests, BeautifulSoup and regular expressions for contact extraction.

Additional ranking logic prioritizes relevant business email addresses, including addresses associated with the candidate website's domain.

The objective is not simply to crawl more pages, but to identify useful pages first.

---

### Challenge 04 — Concurrent Processing

**Problem**

Processing every business sequentially introduces substantial waiting time.

However, unrestricted parallel processing can overload external search services and websites.

**Solution**

A controlled concurrent processing strategy was developed using Python's `ThreadPoolExecutor`.

Businesses are separated into different processing groups depending on the availability of their website.

```mermaid
flowchart TD
    A[Business Batch] --> B{Website Available?}

    B -->|Yes| C[Known Website Queue]
    B -->|No| D[Website Discovery Queue]

    C --> E[Concurrent Contact Crawling]
    D --> F[Restricted Search Workers]
    F --> G[Resolve Website]
    G --> H[Contact Crawling]

    E --> I[Merge Results]
    H --> I

    I --> J[(SQLite Storage)]
```

| Processing Group | Strategy |
| :--- | :--- |
| Known Websites | Concurrent contact enrichment |
| Missing Websites | Restricted concurrent search |
| Previously Enriched Records | Avoid redundant processing |
| Failed Requests | Preserve existing information |
| Completed Records | Persistent storage and status updates |

The enrichment pipeline supports configurable concurrency capped at 16 workers, while missing-website searches use up to three concurrent workers.

This separates network-intensive website discovery from comparatively direct contact crawling.

---

### Challenge 05 — API Failures and Rate Limits

**Problem**

External APIs and search services are not always available.

Common challenges include:

- API timeouts.
- Overloaded endpoints.
- Temporary connection failures.
- Rate limits.
- Incomplete geographical responses.

**Solution**

Fault-tolerant processing mechanisms were implemented:

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>Retry Mechanisms</h3>
      HTTP retries, request timeouts and Retry-After handling.
    </td>
    <td width="50%" valign="top">
      <h3>Endpoint Fallback</h3>
      Alternative Overpass endpoints and cooldown management.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Geographic Fallback</h3>
      Bounding-box queries when administrative-area queries fail.
    </td>
    <td width="50%" valign="top">
      <h3>Record-Level Recovery</h3>
      Individual failures are recorded without unnecessarily discarding an entire processing batch.
    </td>
  </tr>
</table>

The architecture is designed to continue useful processing where possible, even when external services temporarily fail.

---

### Challenge 06 — Persistent Data and Deduplication

Discovering businesses is only the first stage.

The collected information must remain available for subsequent processing, correction, enrichment and export.

SQLite was selected for the independent Business Finder engine.

Implemented mechanisms include:

- Composite identifiers for geographical business records.
- SQLite Write-Ahead Logging.
- Normalized business information.
- Duplicate email and phone prevention.
- Merging newly discovered contacts with existing records.
- Persistent enrichment status.
- Shared lead-sheet synchronization.

The administrative workspace includes an editable spreadsheet-style lead sheet with search, row management, saving and XLSX export.

```mermaid
flowchart LR
    A[Discovered Records] --> B[Normalization]
    B --> C[Duplicate Detection]
    C --> D[Merge Existing Information]
    D --> E[(SQLite)]
    E --> F[Shared Lead Sheet]
    F --> G[XLSX Export]
```

---

### Challenge 07 — Integrating PHP and Python

**Problem**

Geographical discovery and website crawling are long-running tasks.

Executing the entire processing pipeline within a normal PHP page request could interfere with the responsiveness of the main commerce application.

**Solution**

A separate Python HTTP service was developed to handle the Business Finder's data-intensive operations.

The PHP application communicates with the engine through job-based API requests.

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
    W->>D: Store Discovered Records

    loop Progress Polling
        U->>P: Request Progress
        P->>F: Check Job Status
        F-->>P: Return Progress
        P-->>U: Update Interface
    end

    W-->>F: Processing Complete
    F-->>P: Discovery Results
    P-->>U: Display Business Records
```

This architecture separates the commerce application from the long-running business discovery workflow.

> The Business Finder implements intelligent search automation, heuristic decision-making, similarity scoring and deterministic processing. It does not rely on a trained machine-learning model or an external LLM API.

---

## 03 · Customer Experience

<div align="center">

### Public Export Storefront

A modern digital commerce experience designed around international wholesale buyers.

[![EXPLORE STOREFRONT](https://img.shields.io/badge/EXPLORE_STOREFRONT-DOXRINE.COM-214D38?style=for-the-badge&logo=googlechrome&logoColor=white)](https://doxrine.com/)

</div>

### 01 — Homepage & Product Experience

<table width="100%">
  <tr>
    <td colspan="2" align="center">
      <a href="https://doxrine.com/">
        <img src="screenshots/01-home.png" alt="DOXRINE Homepage" width="100%" />
      </a>
      <br>
      <b>Interactive Homepage</b>
      <br>
      <sub>Modern typography, immersive product carousel and nature-inspired visual design.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/02-collection.png" alt="Product Collection" width="100%" />
      <br>
      <b>Product Collection</b>
      <br>
      <sub>Curated presentation of sustainable jute products.</sub>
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

### 02 — Dynamic Wholesale Pricing Engine

Conventional fixed-price shopping systems are not always suitable for international wholesale business.

DOXRINE introduces a dynamic estimation system that considers product size, order quantity, shipping preferences and predefined pricing tiers.

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/03-quick-estimate.png" alt="Quick Wholesale Price Estimator" width="100%" />
      <br>
      <b>Quick Price Estimator</b>
      <br>
      <sub>Instant quantity-based wholesale price estimation.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/05-pricing.png" alt="Advanced Pricing Workspace" width="100%" />
      <br>
      <b>Advanced Pricing Workspace</b>
      <br>
      <sub>Dynamic pricing with air and sea shipping selection.</sub>
    </td>
  </tr>
</table>

### Pricing Logic

```mermaid
flowchart TD
    A[Product Size] --> D[Pricing Engine]
    B[Order Quantity] --> D
    C[Shipping Method] --> D

    D --> E[Minimum Order Validation]
    E --> F[Volume Tier Matching]
    F --> G[Calculate Unit Price]
    G --> H[Calculate Estimated Total]
    H --> I[Quotation Workflow]
```

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>Volume-Based Pricing</h3>
      Automatically selects the applicable configured unit-price tier according to order quantity.
    </td>
    <td width="50%" valign="top">
      <h3>Shipping-Based Rules</h3>
      Separate minimum order requirements and pricing configurations for air and sea routes.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Discount Guidance</h3>
      Displays the next quantity threshold and corresponding unit-price reduction.
    </td>
    <td width="50%" valign="top">
      <h3>Instant Estimation</h3>
      Interactive sliders and quantity controls provide immediate indicative product-cost estimates.
    </td>
  </tr>
</table>

Freight, duties and packaging may be quoted separately.

---

### 03 — Authentication & Customer Communication

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/06-authentication.png" alt="Customer Authentication" width="100%" />
      <br>
      <b>Authentication Experience</b>
      <br>
      <sub>Account registration, login and Google OAuth integration.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/07-customer-chat.png" alt="Customer Live Chat" width="100%" />
      <br>
      <b>Custom Customer Support Chat</b>
      <br>
      <sub>Direct customer-to-staff communication.</sub>
    </td>
  </tr>
</table>

### Customer Features

- Responsive and adaptive user interface.
- Interactive product carousel.
- Product search and category filtering.
- Price-range filtering and sorting.
- Dynamic wholesale pricing.
- Air and sea shipping preferences.
- Minimum order quantity validation.
- Structured quotation requests.
- Customer account management.
- Google OAuth authentication.
- Integrated customer support messaging.
- Online and offline support indicators.

---

## 04 · Admin Workspace

<div align="center">

### Website Control Centre

A centralized operational workspace for managing business activities, website content, employees, customer enquiries and automated market research.

</div>

### 01 — Dynamic Content Management

<table width="100%">
  <tr>
    <td colspan="2" align="center">
      <img src="screenshots/08-homepage-cms.png" alt="Homepage Content Management System" width="100%" />
      <br>
      <b>Homepage Content Management System</b>
      <br>
      <sub>Manage website visuals and product showcase images without modifying source code.</sub>
    </td>
  </tr>
</table>

The content management system allows authorized staff to update homepage elements, product sections, branding and showcase images through the administrative interface.

---

### 02 — Internal & Customer Communication

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/09-team-communication.png" alt="Internal Team Communication" width="100%" />
      <br>
      <b>Internal Team Communication</b>
      <br>
      <sub>Staff messaging, notifications and file sharing.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/10-admin-customer-chat.png" alt="Admin Customer Support Inbox" width="100%" />
      <br>
      <b>Customer Support Inbox</b>
      <br>
      <sub>Centralized customer conversation management.</sub>
    </td>
  </tr>
</table>

### Custom Dual Communication System

Instead of relying entirely on third-party messaging services, two independent communication workflows were developed within the platform.

```mermaid
flowchart TD
    A[DOXRINE Communication] --> B[Customer Support]
    A --> C[Internal Staff Communication]

    B --> D[Public Chat Widget]
    D --> E[Customer Conversations]
    E --> F[Admin Support Inbox]

    C --> G[Employee Workspace]
    G --> H[Team Messaging]
    H --> I[Notifications]
    H --> J[File Attachments]
```

| Customer Communication | Internal Communication |
| :--- | :--- |
| Customer-to-staff messaging | Staff-to-staff messaging |
| Online/offline indicators | Internal notifications |
| Conversation management | Shared communication workspace |
| Periodic message synchronization | File and document attachments |
| Centralized support inbox | Permission-based access |

---

### 03 — Business Finder & Lead Management

<table width="100%">
  <tr>
    <td align="center">
      <img src="screenshots/Screenshot%202026-11-27%20010826.png" alt="Business Finder Admin Workspace" width="100%" />
      <br>
      <b>Business Intelligence & Lead Management Workspace</b>
      <br>
      <sub>City-based business discovery, configurable enrichment and collaborative lead sheets.</sub>
    </td>
  </tr>
</table>

The Business Finder provides authorized staff with a dedicated market discovery environment integrated into the main administration system.

It connects the independent Python processing engine with the PHP business management application.

---

### 04 — Administrative Modules

<table width="100%">
  <tr>
    <td width="33%" valign="top">
      <h3>🎨 Content</h3>
      Homepage CMS<br>
      Product sections<br>
      Showcase images<br>
      Branding
    </td>
    <td width="33%" valign="top">
      <h3>📦 Commerce</h3>
      Product management<br>
      Pricing configuration<br>
      Order management<br>
      Enquiries
    </td>
    <td width="33%" valign="top">
      <h3>💬 Communication</h3>
      Customer support<br>
      Internal team chat<br>
      Notifications<br>
      File attachments
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>🧠 Intelligence</h3>
      Business discovery<br>
      Website resolution<br>
      Contact enrichment<br>
      Lead management
    </td>
    <td width="33%" valign="top">
      <h3>👥 Team Management</h3>
      Employee accounts<br>
      Member management<br>
      Role-based permissions<br>
      Access management
    </td>
    <td width="33%" valign="top">
      <h3>📄 Documents</h3>
      Business lead sheets<br>
      XLSX export<br>
      PDF documents
    </td>
  </tr>
</table>

---

## 05 · System Architecture

DOXRINE follows a modular, multi-service architecture that separates customer-facing commerce, administrative operations and computationally intensive discovery tasks.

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

    M --> P[OpenStreetMap and Overpass]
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
| Intelligence Engine | Python |
| Application Architecture | Modular Core, Domain, Service and UI layers |
| Main Persistence | JSON storage with write locking |
| Business Finder Database | SQLite with WAL |
| Geographic Data | OpenStreetMap |
| Geocoding | Nominatim API |
| Business Discovery | Overpass API |
| Website Search | DDGS |
| Intelligent Matching | SequenceMatcher, heuristic relevance scoring |
| Web Crawling | Requests, BeautifulSoup4 |
| Data Extraction | Regular expressions, HTML parsing |
| Parallel Processing | ThreadPoolExecutor |
| API Communication | HTTP, JSON |
| Processing Architecture | Job-based background processing |
| Authentication | PHP sessions, Google OAuth 2.0 |
| Email Notifications | Custom SMTP implementation |
| Document Generation | Native PHP PDF and XLSX generation |
| Version Control | Git & GitHub |

---

## 06 · Authentication & Security

Security and access-control mechanisms are integrated across customer accounts, employee workspaces and administrative operations.

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 Identity Management</h3>
      Password hashing, Google OAuth integration, identity-token validation and session-based authentication.
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ Access Control</h3>
      Separate administrator, employee and member roles with permission-based authorization.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚙️ Request Protection</h3>
      CSRF validation, authentication throttling and server-side input handling.
    </td>
    <td width="50%" valign="top">
      <h3>📁 Data Protection</h3>
      Separation of private configuration, runtime data and authorized application resources.
    </td>
  </tr>
</table>

Google is the implemented social authentication provider. Facebook and X buttons shown in the interface are reserved UI placeholders.

---

## 07 · What Makes DOXRINE Different?

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>01 · Intelligent Market Discovery</h3>
      Transforms geographical inputs into structured business records through open-data APIs and automated discovery.
    </td>
    <td width="50%" valign="top">
      <h3>02 · Smart Website Resolution</h3>
      Evaluates candidate websites using similarity scoring, geographical relevance and business identity matching.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · Priority-Based Crawling</h3>
      Identifies relevant website pages instead of indiscriminately crawling entire domains.
    </td>
    <td width="50%" valign="top">
      <h3>04 · Controlled Concurrency</h3>
      Separates website discovery and contact extraction into different processing strategies.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>05 · Multi-Service Architecture</h3>
      Combines a PHP commerce platform with an independent Python business intelligence engine.
    </td>
    <td width="50%" valign="top">
      <h3>06 · Dynamic Wholesale Pricing</h3>
      Supports volume-based pricing tiers, shipping preferences and minimum order requirements.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>07 · Custom Communication</h3>
      Provides independent customer support and internal staff communication systems.
    </td>
    <td width="50%" valign="top">
      <h3>08 · Fault-Tolerant Processing</h3>
      Implements API retries, fallback strategies, persistent records and record-level error handling.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>09 · Collaborative Business Operations</h3>
      Integrates lead management, employee permissions, document generation and spreadsheet export.
    </td>
    <td width="50%" valign="top">
      <h3>10 · Dynamic Administration</h3>
      Allows business staff to manage website content, products, pricing and branding without changing application code.
    </td>
  </tr>
</table>

---

## 08 · Engineering Philosophy

DOXRINE was developed with a problem-solving mindset.

The intention was not simply to implement features, but to understand the underlying business and technical challenges before selecting an implementation strategy.

| Engineering Objective | Implemented Approach |
| :--- | :--- |
| Reduce manual research | Automated geographical business discovery |
| Improve website relevance | Heuristic candidate evaluation |
| Reduce unnecessary requests | Targeted and bounded web crawling |
| Improve processing throughput | Controlled concurrent execution |
| Handle service interruptions | Retry and fallback mechanisms |
| Preserve collected information | Persistent database storage |
| Separate intensive workloads | Independent Python processing service |
| Simplify business operations | Integrated administrative workspace |
| Improve customer accessibility | Responsive visual interfaces |

This project represents the intersection of full-stack development, geospatial data processing, intelligent automation, business intelligence and digital commerce.

---

## 09 · Project Access & Confidentiality

This repository serves exclusively as a public visual showcase and technical case study.

The complete application source code, internal configuration, administrative resources and business records are maintained separately.

| Resource | Availability |
| :--- | :--- |
| Live Website | [DOXRINE.COM](https://doxrine.com/) |
| Technical Case Study | Public |
| Application Source Code | Private |
| Business Finder Engine | Restricted |
| Administrative Workspace | Restricted |
| Internal Business Records | Confidential |

The Business Finder is intended for authorized internal market research. Its results depend on geographic data coverage, external API availability and publicly accessible website information.

Discovered contacts require verification and responsible use in accordance with applicable privacy requirements and website access policies.

The inspected payment implementation includes sandbox functionality and should not be interpreted as a completed live payment gateway.

---

<div align="center">

## Experience DOXRINE

**Natural Jute. Modern Retail. Intelligent Business.**

<br>

[![VISIT DOXRINE](https://img.shields.io/badge/VISIT_LIVE_WEBSITE-DOXRINE.COM-214D38?style=for-the-badge&logo=googlechrome&logoColor=white)](https://doxrine.com/)

<br>

**Designed. Engineered. Developed.**

Full-Stack Development · Business Intelligence · Intelligent Automation

Developed by **Arafat Rahman Lisan**

[![GitHub](https://img.shields.io/badge/GitHub-Arafat_Rahman_Lisan-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/arafat-rahman-lisan)

© 2026 DOXRINE

</div>
