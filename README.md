# AI Cyber Response Elements

## One-sentence benefit

Helps organisations practise and approve response plans for cyber incidents involving AI systems.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![AI cyber response workspace](docs/screenshot.png)

## Main features

- See all response exercises.
- Search by scenario, owner or status.
- Add a new exercise.
- Move exercises toward approval.
- Reuse the response cards in different websites.

## Technology used

Lit Web Components run the screens and Spring Boot runs the shared service. The project uses TypeScript and Java.

## Installation instructions

Install Java 21, Maven and Node.js. Run `cd backend && mvn spring-boot:run` in one terminal. Run `npm ci && npm run dev` in another.

## Commercial licensing/contact

For commercial use or collaboration, contact Amitesh2022 through the GitHub profile.

## Business problem and users

AI services create new security and recovery risks. This product helps security teams, service owners and public authorities practise a coordinated response before a real incident happens.

## Key workflows

Review exercises, search for a scenario, add a response drill, assign an owner and move the plan through review to approval.

## Lit and Web Components highlights

The product is made from reusable parts that can work inside React, Vue, Angular or a normal website. Automated checks confirm that the reusable cards show the right information.

## Java backend highlights

The Java service lists, searches, creates and updates response exercises. It checks incoming information, returns clear errors and provides a health check.

## Architecture and state flow

The reusable browser parts call the Java service. The service saves each exercise and returns the latest information to every screen.

## Accessibility and responsive behaviour

The product uses normal buttons and fields, readable status text and layouts that fit narrow pages as well as large screens.

## Verification commands

`npm test`, `npm run build`, and `cd backend && mvn test package`.

## Project structure

`src` contains the reusable web parts, `backend` contains the Java service, and `docs` contains the screenshot and demo.

## Tradeoffs

Exercise information is illustrative and stored in memory. A live product would use secure plans, incident evidence and protected access.

## Roadmap

Add exercise timelines, contact trees, evidence uploads, lessons learned and examples for other web frameworks.
