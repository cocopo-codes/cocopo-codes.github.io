---
layout: single
title: "Engineering"
description: "Coco Poley's QA automation, data quality, and analytics engineering work at WEX, Apple, and FieldStack, plus AI-assisted tools and open-source projects on GitHub."
permalink: /engineering/
author_profile: true
---


<p class="lede">Seven years of making sure data and software do what everyone thinks they do.</p>

<div class="in-short"><strong>In short</strong>Coco Poley worked in QA test automation, data quality, and analytics engineering from 2016 to 2023 at Apple, FieldStack, and WEX, testing payments data, APIs, ecommerce storefronts, and point-of-sale software. Since 2023 Coco has built and tested AI-assisted apps and tools while working in technical content.</div>

<div class="stat-band">
  <div class="stat"><b>1,500+</b><span>automated dbt regression tests</span></div>
  <div class="stat"><b>250</b><span>automated Ranorex tests for partner storefronts</span></div>
  <div class="stat"><b>20+</b><span>languages covered in Apple's iPhone 7 launch suite</span></div>
  <div class="stat"><b>8</b><span>AI-built demo apps, public on GitHub</span></div>
</div>

**Tools I've used in production:** dbt, Snowflake, Redshift, PostgreSQL, Oracle, Airflow, Fivetran, Qlik, Python, Jupyter, SQL, Java, Karate, Cucumber, Selenium, Ranorex, Postman, qTest, Git, Claude Code, Cursor, GitHub Copilot.

[Read my resume](/resume/){: .btn .btn--primary} [See my GitHub](https://github.com/cocopo-codes/){: .btn .btn--inverse}

## Case studies

### WEX: data quality for payments data {#wex-data-quality}

**Senior Data QA Engineer, then Analytics Engineer II · 2020–2023**

WEX is a payments company, so every number in its data warehouse is money. I built automated test suites at the source, transform, and output levels for six Agile data mart teams covering risk, revenue, and marketing data.

- Engineered and maintained **1,500+ automated dbt regression tests** in the primary data warehouse.
- Built Python test suites in Jupyter for cross-database ETL testing.
- Moved into analytics engineering: built dbt models for data marts in Snowflake, ingestion from AWS, FTP, Oracle, and PostgreSQL with Qlik and Fivetran, and Airflow DAGs for deployment.
- Wrote the onboarding curriculum for new Data Quality Engineers, growing the internal training library by 200%.

### WEX: QA team lead {#wex-qa-team-lead}

**Software QA Engineer II and QA Team Lead · 2019–2020**

- Led a QA team of three engineers.
- Built and maintained Karate and Cucumber (Java) test suites for REST and GraphQL APIs.
- Maintained 100+ API regression cases in qTest and Postman, and 700+ manual regression cases for the WEX EDGE Hotel and Tires applications.

### Apple: iPhone 7 launch {#apple-iphone-7-launch}

**Quality Assurance Specialist and Expert · 2016–2017**

- Planned and ran Apple's first automated test suite for the iPhone 7 launch on apple.com/shop, covering hundreds of pages in 20+ languages.
- Tested Apple Store app updates ahead of the August 2016 release.

### FieldStack: ecommerce and point of sale {#fieldstack}

**Quality Assurance Lead · 2017–2019**

- Built a 250-test automated Ranorex suite covering partner ecommerce storefronts.
- Tested point-of-sale software and online stores that handled real payments.

### The Ontology Checker {#the-ontology-checker}

**AI-assisted tool**

A Vite app I built in VS Code with GitHub Copilot. It calls the OpenAI, Gemini, and Anthropic APIs to pull the real queries Google fans out for a topic, finds gaps in what Google knows, and reports search intent.

The first version had a quiet bug: the model was guessing the fanout queries instead of reading them. The output looked right, so nobody would have noticed. I caught it and rebuilt the tool to capture the real queries from the API response. An article planned with the fixed tool became Google's top-cited source for its topic within 12 hours.

### dbt Coalesce 2022 {#coalesce}

I conceived and led a talk at dbt Labs' annual conference on why a Business Analyst, an Analytics Engineer, and a Data Quality Engineer all asked for dbt, and how it helped WEX modernize its enterprise data platform. I also coached both co-presenters through their first conference talk.

[Watch the talk on YouTube →](https://www.youtube.com/watch?v=itcp28mup3c)

## Projects on GitHub {#projects}

<div class="card-grid">
  <div class="card"><h3>dbt test examples</h3><p>dbt test examples I wrote in 2021 to train colleagues, when few existed online.</p><a class="more" href="https://github.com/cocopo-codes/dbtTestExamples">See the repo →</a></div>
  <div class="card"><h3>GetInsight</h3><p>Python Jupyter notebooks that pull Mars InSight weather data from the NASA API and export it as sample datasets.</p><a class="more" href="https://github.com/cocopo-codes/getInsight">See the repo →</a></div>
  <div class="card"><h3>Counterpoint</h3><p>A private, local word-count app for writers, built with Vue.js and HTML.</p><a class="more" href="https://github.com/cocopo-codes/counterpoint">See the repo →</a></div>
  <div class="card"><h3>TinyMCE demo apps</h3><p>Eight working demos in React, Angular, Vue.js, and JavaScript, built with AI tools and tested before publishing.</p><a class="more" href="https://github.com/tinymce/?q=blog&type=all">See the repos →</a></div>
</div>

## Writing about QA and data

- [Why your data needs a QA process](https://stackoverflow.blog/2021/09/13/why-your-data-needs-a-qa-process/), Stack Overflow Blog (as Corissa E. Haury)
- [Can PostgreSQL work as a data warehouse?](https://blog.panoply.io/postgresql-data-warehouse), Panoply Blog (as Corissa Haury)
- [The pros and cons of open-source software in data analytics](https://blog.panoply.io/pros-and-cons-of-open-source-in-data-analytics), Panoply Blog (as Corissa Haury)

<div class="cta-band">
  <h2>Hiring for QA or data quality?</h2>
  <p>I'm looking for QA automation, data quality, and analytics engineering roles in Madrid or remote across Europe.</p>
  <a class="btn" href="mailto:coco_writes@icloud.com">Email me</a>
  <p>Or read <a href="/resume/">my resume</a>.</p>
</div>
