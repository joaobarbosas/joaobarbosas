# João Pedro Sanches

I'm a full stack developer in Florianópolis, Brazil (UTC-3). At Astro 7 I work on supplier onboarding for a B2B healthcare marketplace, with Java and Spring Boot on the back end and Next.js on the front.

I got into development through QA. At X.Digital I tested the product and supported its users for about four months, then moved to the dev team.

[Portfolio](https://joao-portfolio-lake.vercel.app) · [LinkedIn](https://linkedin.com/in/joaopedrosanchess) · [joaopedrosanches370@gmail.com](mailto:joaopedrosanches370@gmail.com)

## Work

**Astro 7**, since September 2026. Mostly the supplier invitation flow and the screens around it. One story I took on both sides, API and interface: what should happen when the person you invite already has an account.

**Facility Consignado**, December 2025 to August 2026. Payroll loans. Each partner bank had its own portal, and people were typing into all of them by hand. I wrote a bot for each one, more than 15 in total, using Selenium and Playwright. They checked credit margin and submitted loan applications, and some also downloaded reports. A run took about 2 minutes on average.

**X.Digital Brasil**, June to December 2025. After QA, I worked on Pix payments and webhooks in Node.js.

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

I mostly use Java, Spring Boot, C#, .NET, TypeScript, React, Next.js, PostgreSQL and Docker.
