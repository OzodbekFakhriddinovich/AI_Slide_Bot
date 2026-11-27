# AI Slide Bot

A Telegram bot that generates presentations with AI in about one minute. Send a topic, get a ready-made slide deck.

## Features

- Generate a presentation from a topic directly in Telegram
- Exports to PowerPoint (.pptx) [add PDF / Word if they work]
- AI-generated slide content [mention languages, e.g. Uzbek, Russian, English]
- User data stored in PostgreSQL
- [Add other real features, e.g. balance/payment system, themes, templates]

## Tech Stack

- Java 17
- Spring Boot 3.4
- Spring Data JPA + PostgreSQL
- Telegram Bots (telegrambots-spring-boot-starter)
- Apache POI (PowerPoint generation)
- Google Cloud AI Platform [change if you use another AI provider]
- OkHttp, Jackson, Lombok
- Maven

## How It Works

1. The user sends a topic to the bot in Telegram.
2. The bot asks the AI model to write the slide content.
3. The content is converted to a .pptx file using Apache POI.
4. The bot sends the finished file back to the user.

## Getting Started

### Requirements

- JDK 17+
- PostgreSQL
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- [AI provider credentials]

### Setup

```bash
git clone https://github.com/OzodbekFakhriddinovich/AI_Slide_Bot.git
cd AI_Slide_Bot
```

Set your configuration in `src/main/resources/application.properties`
(or as environment variables). Never commit real tokens or passwords.

```properties
telegram.bot.token=YOUR_BOT_TOKEN
telegram.bot.username=YOUR_BOT_USERNAME
spring.datasource.url=jdbc:postgresql://localhost:5432/slidebot
spring.datasource.username=YOUR_DB_USER
spring.datasource.password=YOUR_DB_PASSWORD
```

[Check these property names against your real application.properties and fix them.]

### Run

```bash
./mvnw spring-boot:run
```

## Roadmap

- [ ] Add unit and integration tests
- [ ] Improve slide design and themes
- [ ] Improve Uzbek language support
- [ ] Clean up and refactor the codebase
- [ ] [Your own plans]

## Contributing

Issues and pull requests are welcome.

## License

[MIT: add a LICENSE file to the repository]

## Author

Ozodbek Jalilov, Tashkent, Uzbekistan
GitHub: [@OzodbekFakhriddinovich](https://github.com/OzodbekFakhriddinovich)
