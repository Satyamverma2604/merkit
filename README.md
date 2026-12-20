# Merkit

**Article publishing and digital time capsules**

Merkit lets people publish articles today or schedule multimedia content for a future date. Readers can search for articles and explore content by location on a map. The platform also includes AI chat, user profiles, and notifications.

## How time capsules work

Imagine writing down your predictions for the coming year. You can put them in a digital time capsule, add media, and choose a delivery date. When that date arrives, Merkit’s backend handles delivery, even if you’ve closed the browser.

1. **Create** a capsule with the content and media you want to preserve.
2. **Schedule** it by choosing when the content should be delivered.
3. **Revisit** your predictions after delivery and compare them with what happened.

## Features

| Feature | What you can do |
| --- | --- |
| Articles | Write and publish articles for readers to discover. |
| Digital time capsules | Combine text and media and schedule delivery for a future date. |
| Search and maps | Find content by searching or exploring a location on the map. |
| AI chat | Ask questions and exchange messages with an AI assistant. |
| Profiles and notifications | Manage your profile and review notifications. |

## Architecture

The React frontend communicates with a Java Spring Boot backend through REST APIs. Spring MVC handles incoming requests, while Spring Data JPA manages access to MySQL. Scheduled delivery runs on the server independently of the browser.

```mermaid
flowchart TD
    UI["React web app"] -->|REST requests| MVC["Spring MVC controllers"]
    MVC --> Services["Spring Boot services"]
    Scheduler["Scheduled delivery"] --> Services
    Services --> JPA["Spring Data JPA"]
    JPA --> DB[("MySQL")]
```

## Source code

| Repository | Responsibility |
| --- | --- |
| [merkit](https://github.com/Satyamverma2604/merkit) | React and Vite frontend for publishing, discovery, chat, and capsule creation |
| [merkit-server](https://github.com/Satyamverma2604/merkit-server) | Spring Boot REST APIs, data access, and scheduled delivery |

To check out both parts of the application side by side, run the following commands from your development directory.

```bash
git clone https://github.com/Satyamverma2604/merkit.git
git clone https://github.com/Satyamverma2604/merkit-server.git
```

## Author

[Satyam Verma](https://github.com/Satyamverma260
