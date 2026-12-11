# CurrencyTracker API

A REST API for tracking crypto and fiat currency portfolios. Users create portfolios, record buy and sell transactions, and see portfolio summaries valued with live market prices.

Built with **ASP.NET Core 8** following **Clean Architecture**.

## Features

- **Portfolios and transactions:** create, update and delete portfolios; record buy/sell transactions; get a per-portfolio summary.
- **Live market data:** crypto prices from CoinGecko and fiat exchange rates from Frankfurter.
- **Resilient HTTP clients:** Polly retry with exponential backoff (3 attempts) and a circuit breaker (opens after 5 failures for 30 s), plus request timeouts.
- **Authentication:** JWT access tokens with refresh tokens, Google sign-in, email verification, and forgot/reset password flows. Passwords are hashed with BCrypt.
- **Validation:** FluentValidation for every request DTO.
- **Logging:** structured logging with Serilog to the console, Seq and PostgreSQL.
- **Consistent responses:** a shared `ApiResponse` wrapper and global exception handling middleware.

## Architecture

```
src/
├── CurrencyTracker.Domain          # Entities (User, Portfolio, Transaction, RefreshToken) and enums
├── CurrencyTracker.Application     # Services, interfaces, DTOs, validators, AutoMapper profiles
├── CurrencyTracker.Infrastructure  # EF Core DbContext, repositories, external API clients, JWT and Google auth
└── CurrencyTracker.API             # Controllers, middleware, Swagger and DI setup
```

Dependencies point inward: the Domain layer has no dependencies, and external services (market data, auth, email) are hidden behind interfaces such as `IPriceProvider`, `ITokenService` and `IExternalAuthProvider`.

## Tech Stack

| Area | Technologies |
|---|---|
| Framework | ASP.NET Core 8 Web API, C# |
| Data | Entity Framework Core 8, PostgreSQL 16, generic repository |
| Auth | JWT Bearer, refresh tokens, Google.Apis.Auth, BCrypt |
| Libraries | AutoMapper, FluentValidation, Polly |
| Logging | Serilog, Seq |
| Tooling | Docker Compose, Swagger |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in and receive access and refresh tokens |
| POST | `/api/auth/refreshToken` | Get a new access token |
| POST | `/api/auth/google-login` | Sign in with Google |
| POST | `/api/auth/logout` | Revoke a refresh token |
| GET | `/api/auth/verify-email` | Verify an email address |
| POST | `/api/auth/forgot-password` | Request a password reset |
| POST | `/api/auth/reset-password` | Reset the password |
| GET / PUT / DELETE | `/api/users/me`, `/api/users` | View, update or delete your profile |
| GET / POST | `/api/portfolios` | List your portfolios or create one |
| GET / PUT / DELETE | `/api/portfolios/{id}` | Get, update or delete a portfolio |
| GET | `/api/portfolios/{id}/summary` | Portfolio summary with current values |
| POST | `/api/transactions` | Add a buy or sell transaction |
| GET / PUT / DELETE | `/api/transactions/{id}` | Get, update or delete a transaction |
| GET | `/api/transactions/portfolio/{portfolioId}` | List a portfolio's transactions |
| GET | `/api/market/price/{baseCurrency}?quoteCurrency=TRY` | Current price of a currency or coin |

Full request and response schemas are available in Swagger when the app is running.

## Getting Started

**Requirements:** .NET 8 SDK, Docker

1. Create a `.env` file in the repository root for Docker Compose:

   ```env
   POSTGRES_USERNAME=postgres
   POSTGRES_PASSWORD=your_password
   POSTGRES_DB=currencytracker
   SEQ_PASSWORD=your_seq_password
   ```

2. Start PostgreSQL and Seq:

   ```bash
   docker compose up -d
   ```

3. Set the secrets with .NET user secrets:

   ```bash
   cd src/CurrencyTracker.API
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=currencytracker;Username=postgres;Password=your_password"
   dotnet user-secrets set "JwtSettings:SecretKey" "a-long-random-secret-key"
   dotnet user-secrets set "GoogleAuthSettings:ClientId" "your-google-client-id"
   dotnet user-secrets set "CoinGeckoApi:ApiKey" "your-coingecko-api-key"
   ```

4. Apply the migrations and run the API:

   ```bash
   dotnet ef database update --project ../CurrencyTracker.Infrastructure
   dotnet run
   ```

5. Open Swagger at `http://localhost:5172/swagger`. Logs are visible in Seq at `http://localhost:5341`.
