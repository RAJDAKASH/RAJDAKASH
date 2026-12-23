<a href="https://rajdakash.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" width="100%" alt="Akash Raj, Senior SDET at Uniphore in Bangalore. I test AI agents and build the frameworks teams rely on. Five test suites, all green.">
  </picture>
</a>

### Akash Raj · Senior SDET at [Uniphore](https://www.uniphore.com/) · Bangalore, India

I test AI agents and own my team's automation framework: its design, its shared components, and the skills that let everyone contribute. The work spans UI and API automation for agentic applications.

Nine years of building automation for data, API, web and mobile products. Before Uniphore, I worked at Swiggy, Informatica and Infosys.

[**Portfolio**](https://rajdakash.github.io) · [**LinkedIn**](https://www.linkedin.com/in/akash-r-7a422117a/)

## Start here

### [agent-test-kit](https://github.com/RAJDAKASH/agent-test-kit) [![tests](https://github.com/RAJDAKASH/agent-test-kit/actions/workflows/tests.yml/badge.svg)](https://github.com/RAJDAKASH/agent-test-kit/actions/workflows/tests.yml)

A reusable framework for testing an AI agent through its API and its chat page.

- **Checks what the agent did, not how it worded it.** An agent phrases its answer differently on every run. So the checks look at which tools it used, what changed, and whether its numbers match the data.
- **A new case is a short data file.** A teammate adds one with no code. A skill file shows an AI coding assistant how to add one the right way.
- **It proves its own checks.** One command plants eight faults in the agent, one at a time. The build fails unless the suite catches every one.

## Projects

Each project is a small framework with reusable parts, and each one runs on every push. For five of them, I broke the code on purpose, and the README shows what the tests said.

| Project | What it shows | Built with | Checks |
|---|---|---|---|
| [agent-test-kit](https://github.com/RAJDAKASH/agent-test-kit) | A framework for testing an AI agent through its API and its chat page, with cases written as data files | JavaScript, Playwright | [![tests](https://github.com/RAJDAKASH/agent-test-kit/actions/workflows/tests.yml/badge.svg)](https://github.com/RAJDAKASH/agent-test-kit/actions/workflows/tests.yml) |
| [playwright-store-tests](https://github.com/RAJDAKASH/playwright-store-tests) | A UI framework with a page object, a sign-in fixture and runs in four browser setups | JavaScript, Playwright | [![tests](https://github.com/RAJDAKASH/playwright-store-tests/actions/workflows/tests.yml/badge.svg)](https://github.com/RAJDAKASH/playwright-store-tests/actions/workflows/tests.yml) |
| [cypress-data-explorer-tests](https://github.com/RAJDAKASH/cypress-data-explorer-tests) | A framework with custom commands that compares the screen with the source data | JavaScript, Cypress | [![tests](https://github.com/RAJDAKASH/cypress-data-explorer-tests/actions/workflows/tests.yml/badge.svg)](https://github.com/RAJDAKASH/cypress-data-explorer-tests/actions/workflows/tests.yml) |
| [data-query-tests](https://github.com/RAJDAKASH/data-query-tests) | Checking queries that join a database, a Parquet file and a CSV file | Python, pytest, DuckDB | [![tests](https://github.com/RAJDAKASH/data-query-tests/actions/workflows/tests.yml/badge.svg)](https://github.com/RAJDAKASH/data-query-tests/actions/workflows/tests.yml) |
| [cart-api-tests](https://github.com/RAJDAKASH/cart-api-tests) | API tests for bad input, safe retries and parallel requests | Java, Rest Assured, TestNG | [![tests](https://github.com/RAJDAKASH/cart-api-tests/actions/workflows/tests.yml/badge.svg)](https://github.com/RAJDAKASH/cart-api-tests/actions/workflows/tests.yml) |
| [TheEastMart](https://github.com/RAJDAKASH/TheEastMart) | A UI automation framework that estimates whether a failure is a valid defect | Java, Selenium, OpenNLP | [![checks](https://github.com/RAJDAKASH/TheEastMart/actions/workflows/checks.yml/badge.svg)](https://github.com/RAJDAKASH/TheEastMart/actions/workflows/checks.yml) |

## How I build a framework

1. **Shared parts first.** Page objects, fixtures and custom commands live in one place. A fix there fixes every test that uses it.
2. **A new test in minutes.** Cases are short data files with a small set of named checks. Skill files show a teammate, or their AI assistant, how to add one.
3. **Check what it did.** For an AI agent, the checks look at the tools it used, what changed, and whether the numbers match the source.
4. **Prove the checks.** I break the code on purpose. A check that still passes is not a check, so it gets fixed or removed.

## Experience

**Uniphore**, Senior SDET
- Own the automation framework, from its design to its upkeep.
- Create shared components and skills that teammates plug into their own work.
- Automate AI agents through the UI and the API, using Cypress and Playwright in JavaScript.

**Swiggy**, Senior SDET
- Owned testing of the cart and order-tracking pages, across the API and the Android and iOS apps.
- Automated mobile tests with Appium and BrowserStack, and API tests with Rest Assured and TestNG.
- Ran sprints as Scrum Master and handled production deployments with Jenkins.

**Informatica**, Quality Assurance Engineer
- Automated tests for cloud data migration and mapping with Java, Selenium and Rest Assured.
- Moved PowerCenter assets to the cloud on AWS and Azure, and ran ETL jobs.

**Infosys**, Test Analyst
- Designed data-driven and behaviour-driven frameworks for web, API and mobile apps, and led a team of four.
- Won a hackathon with a framework that classifies defects automatically.

## Tools

- **Languages:** JavaScript, Java, Python, SQL
- **Web and mobile:** Playwright, Cypress, Selenium, Appium, Cucumber, BrowserStack
- **API:** Rest Assured, Charles
- **Build and run:** GitHub Actions, Jenkins, Docker, Maven, TestNG, Linux
- **Data:** ETL testing, Informatica IICS, Kibana

## Education and certifications

- **B.Tech**, Biju Patnaik University of Technology
- Introduction to Generative AI, Google Cloud
- Vector Databases: An Introduction with Chroma DB, SkillUp
- Cypress end to end testing and intercepting network call, Coursera Project Network
- API Testing Using Rest Assured Test Automation Tool, Coursera
- Programming for Everybody (Getting Started with Python), University of Michigan
