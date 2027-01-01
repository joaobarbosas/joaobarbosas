# João Pedro Sanches

I'm a Java software engineer in Florianópolis, Brazil (UTC-3). At Astro 7 I build supplier onboarding for a B2B healthcare marketplace, with Java and Spring Boot on the back end and Next.js on the front.

I got into development through QA. At X.Digital I tested the product and supported its users for about four months, then moved to the dev team.

[Portfolio](https://joao-portfolio-lake.vercel.app) · [LinkedIn](https://linkedin.com/in/joaopedrosanchess) · [joaopedrosanches370@gmail.com](mailto:joaopedrosanches370@gmail.com)

## Work

**Astro 7**, since September 2026. Mostly the supplier invitation flow and the screens around it. One story I took on both sides, API and interface: what should happen when the person you invite already has an account.

**Facility Consignado**, December 2025 to August 2026. Payroll loans. Each partner bank had its own portal, and people were typing into all of them by hand. I wrote a bot for each one, more than 15 in total, using Selenium and Playwright. They checked credit margin and submitted loan applications, and some also downloaded reports. By hand, an application took 10 to 15 minutes, depending on the bank. With the bots it took about 2.

**X.Digital Brasil**, June to December 2025. After QA, I worked on Pix payments and webhooks in Node.js. While in QA and support, I also set up digital certificates on servers for government agencies.

## Freedom AI

A personal planning assistant for people who want to work remotely or live abroad. It's in development and the code is private. The back end is Java 21 and Spring Boot with PostgreSQL, and the front end is Next.js.

The assistant can't change your data by itself. It can only propose:

```mermaid
flowchart LR
    P[Assistant proposes<br/>a change] --> R{You review it}
    R -- confirm --> C{Has the data<br/>changed since?}
    C -- no --> E[Runs once,<br/>in one transaction]
    C -- yes --> P2[New version<br/>to review]
    R -- edit --> P2
    P2 --> R
    R -- reject --> X[Nothing changes]
```

It also picks between AI models for each request, and moves to another one when a model fails or runs out of quota. The back end has more than 1,800 automated tests running on GitHub Actions.

## Your Home

[yourhomedigital.com.br](https://yourhomedigital.com.br) is a rental site for Florianópolis. I built all of the software: the website, the CRM behind it and the cloud setup. It's in production, and rentals have already been closed through it. The code is private, but this is how it fits together:

```mermaid
flowchart LR
    B[Browser] --> W[React 19 on Vercel]
    W --> A[ASP.NET Core API<br/>Docker on Render]
    A --> D[(PostgreSQL<br/>on Neon)]
    A --> C[Cloudinary<br/>photos]
    A --> E[Brevo<br/>email]
    U[UptimeRobot] -. /health .-> A
```

A small thing it taught me: UptimeRobot checks with `HEAD` by default, and an endpoint mapped only for `GET` won't answer it.

## Code you can read here

- [BankRadar](https://github.com/joaobarbosas/BankRadar) reads credit rates from Brazil's Central Bank and sends an email when one falls below 2% a month. It's a C# demo project. The rate parser and the alert rule have unit tests; the scraper doesn't.
- [Thoughts Manager](https://github.com/joaobarbosas/toughts) is an older Node.js study project. I came back to it later to fix who is allowed to edit a note, and added tests for that.

I mostly use Java, Spring Boot, TypeScript, React, Next.js, PostgreSQL and Docker. I also work with C# and .NET.
