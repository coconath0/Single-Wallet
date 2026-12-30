# SingleWallet

SingleWallet is a full-stack banking app where users can connect their bank accounts, see all their transactions, move money and ask questions about their finances in one place.

I designed the interface in Figma and led the front end in Angular and TypeScript. This was a team project with four people, including me. My three teammates built the Spring Boot back end and parts of the front end.

## Features

- Connect bank accounts through the Plaid API
- See balances, spending and recent activity on one dashboard
- Search and sort transactions across all connected banks
- Move money between accounts, once or on a schedule
- Ask finance questions in an AI chat powered by Gemini
- Register, sign in, and recover a username or password
- Update profile and password settings

## What I worked on

- Designed the interface in Figma
- Built the sign-in, registration, accounts, settings and AI chat pages, plus the navigation bar
- Built most of the dashboard, including a bar chart made with only Angular and CSS
- Built the route guard and most of the front-end login service
- Wrote 31 Vitest tests for the registration, settings, accounts and AI chat pages

## Tech stack

| Part | Tools |
| --- | --- |
| Front end | Angular, TypeScript, HTML, CSS |
| Back end | Java 17, Spring Boot |
| Database | PostgreSQL on Supabase |
| Services | Plaid API, Gemini |
| Testing | Vitest, JUnit 5, Mockito |

## Project structure

```text
SingleWallet/
├── src/main/java/          # Back end: controllers, services, repositories, models
├── src/main/resources/     # Back-end settings
├── src/test/java/          # Back-end tests
└── frontend/
    └── src/
        ├── app/
        │   ├── components/ # Navigation bar
        │   ├── guards/     # Sends signed-out users to the sign-in page
        │   ├── pages/      # One folder per page
        │   ├── resolvers/  # Loads wallet data before a page opens
        │   └── services/   # All calls to the back end
        └── story-tests/    # Front-end tests by feature
```

## Pages

| Path | Page | Sign-in needed |
| --- | --- | --- |
| `/login` | Sign in | No |
| `/register` | Create an account | No |
| `/forgot-username` | Recover a username | No |
| `/forgot-password` | Request a password reset | No |
| `/reset-password` | Set a new password | No |
| `/dashboard` | Overview | Yes |
| `/accounts` | Connected bank accounts | Yes |
| `/transactions` | Transaction history | Yes |
| `/transfer` | Move money | Yes |
| `/recurring` | Scheduled transfers | Yes |
| `/assistant` | AI chat | Yes |
| `/settings` | Profile and password | Yes |

## Run it locally

You need Java 17 or newer and a current version of Node.js.

### 1. Add your settings

Copy the example file, then fill in your own database, Plaid, email and Gemini details:

```bash
cp src/main/resources/application-local.properties.example src/main/resources/application-local.properties
```

Git ignores `application-local.properties`, so your keys stay on your computer. Never commit real keys.

### 2. Start the back end

```bash
./mvnw spring-boot:run
```

It runs at `http://localhost:8080`.

### 3. Start the front end

In a second terminal:

```bash
cd frontend
npm install
npx ng serve
```

Open `http://localhost:4200`.

## Run the tests

```bash
# Front end
cd frontend
npm run test:stories

# Back end, from the main folder
./mvnw test
```

## More details
- [About Project](README-main.md)
- [Front-end guide](frontend/README.md)
- [Project structure](PROJECT_STRUCTURE.md)
- [Plaid setup](PLAID_INTEGRATION_GUIDE.md)