# Logging Policy

Structured, secret-safe, environment-driven logging for `apps/api`. This is the single source of truth for how logging is configured and used across the backend. It mirrors the architecture rules in `CLAUDE.md`: inversion of control via abstract DI tokens, `as const` enums instead of magic strings, strict typing, and no comments.

## Stack (non-negotiable)

| Package | Role |
|---|---|
| `nestjs-pino` | NestJS integration — buffered bootstrap logs, automatic HTTP request logging |
| `pino` | High-performance structured JSON logger |
| `pino-pretty` | Colorized, human-readable console output (development) |

- `console.log` / `console.error` are **forbidden** in application code. Use the injected logger.
- Do not introduce `winston`, `bunyan`, or a second logging library.

## Architecture

Logging follows the same IoC contract as every other dependency: handlers and services depend on an **abstract class**, never on a concrete logger.

```
apps/api/src/common/logging/
├── logging.module.ts          ← @Global() module, wires the interceptor + ILogger
├── logging.abstract.ts        ← ILogger abstract class (the DI token)
├── pino-logger.service.ts     ← PinoLoggerService implements ILogger
├── logging.interceptor.ts     ← APP_INTERCEPTOR, logs GraphQL operations
├── log-event.enum.ts          ← LogEvent as-const enum (no magic strings)
└── index.ts
```

### The `ILogger` contract

```typescript
export type LogFields = Record<string, unknown>

export abstract class ILogger {
  abstract debug(fields: LogFields, message: string): void
  abstract info(fields: LogFields, message: string): void
  abstract warn(fields: LogFields, message: string): void
  abstract error(fields: LogFields, message: string): void
}
```

- Always pass a structured `fields` object first, then a message. **Never concatenate values into the message string.**
- `PinoLoggerService extends ILogger` and delegates to the injected `PinoLogger`.
- Module wires it the standard way: `{ provide: ILogger, useClass: PinoLoggerService }`.
- `ILogger` is a **global abstraction** (alongside `IDatabaseService` and `IEventEmitter`) — exported from `common/logging` and available to every module.

### Bootstrap

`main.ts` creates the app with buffered logs and swaps in the Pino logger so framework startup logs are captured in the same format:

```typescript
const app = await NestFactory.create(AppModule, { bufferLogs: true })
app.useLogger(app.get(Logger))
```

## Log format

Structured **JSON Lines**. Every entry carries:

| Field | Source | Example |
|---|---|---|
| `level` | logger | `"info"`, `"error"` |
| `time` | ISO 8601 timestamp | `"2026-06-28T16:26:09.802Z"` |
| `pid` / `hostname` | process | `8813` |
| `context` | NestJS class/module name | `"NestFactory"` |
| `msg` | message / `LogEvent` value | `"operation.success"` |

GraphQL operations additionally attach: `operation`, `operationType`, `userId`, `durationMs`, and `err` (when present). HTTP requests attach `req`, `res`, and `responseTime` via `nestjs-pino` middleware.

## Log levels

| Level | When to use |
|---|---|
| `error` | Failures and exceptions that need attention. Always include the serialized error in `err`. |
| `warn` | Unexpected but handled conditions (rate limit approached, retry, soft-degradation). |
| `info` | Important business events: signup, login, resource created, email sent, security events, operation success. |
| `debug` | Tracing detail for local development only. Never relied upon in production. |

The active level is controlled by `LOG_LEVEL` (default `info`).

## Operation logging (interceptor)

`LoggingInterceptor` is registered globally via `APP_INTERCEPTOR` and logs **root-level GraphQL operations only** (nested field resolvers are skipped via `info.path.prev`). It records:

- `operation` — the GraphQL field name
- `operationType` — `query` | `mutation` | `subscription`
- `userId` — from the authenticated request, or `null`
- `durationMs` — wall-clock execution time

Outcomes use the `LogEvent` enum — never raw strings:

```typescript
export const LogEvent = {
  OPERATION_SUCCESS: 'operation.success',
  OPERATION_ERROR: 'operation.error',
  SUBSCRIPTION_START: 'subscription.start',
  SUBSCRIPTION_ERROR: 'subscription.error',
} as const
```

Success → `info(fields, LogEvent.OPERATION_SUCCESS)`; failure → `error({ ...fields, err }, LogEvent.OPERATION_ERROR)`.

## What to log

- Errors and exceptions, with the error serialized into the `err` field (stack trace included).
- Important business events (signup, payment, invitation, resource lifecycle).
- External-service interactions (outbound API calls, emails).
- Security-relevant events (login attempts, permission denials).

## What NOT to log

Never log secrets or PII. The following are redacted automatically by Pino (`censor: '[Redacted]'`) and must also be kept out of custom `fields`:

```
req.headers.authorization
req.headers.cookie
res.headers["set-cookie"]
password, *.password
token, *.token
accessToken, *.accessToken
apiKey, *.apiKey
```

- Prefer `userId` over email/name when identifying a user.
- Do not log full request/response bodies.
- Do not leave `debug` noise in production paths.

## Error logging

- Domain errors extend the shared exception hierarchy in `common/errors`; they are logged at `error` level with the error in `err`.
- The interceptor logs operation failures automatically — handlers should not double-log an exception they rethrow.
- Bootstrap failures are logged with `fatal` before `process.exit(1)`.

## Environment configuration

| Variable | Default | Effect |
|---|---|---|
| `LOG_LEVEL` | `info` | Minimum level emitted |
| `LOG_DIR` | `<cwd>/logs` | Directory for the JSONL file (`app.jsonl`) |
| `LOG_PRETTY` | `true` | Pretty-print to console; set `false` in production |

**Development:** pretty console output + JSONL file. **Production:** set `LOG_PRETTY=false`, raise `LOG_LEVEL` as needed, and ship `app.jsonl` to an external aggregator (log rotation is not built in).

## Checklist

- [ ] Depend on `ILogger`, never a concrete logger or `console`.
- [ ] Structured `fields` object first, static message second — no string concatenation.
- [ ] Event/outcome names come from a `LogEvent`-style `as const` enum.
- [ ] No secrets, tokens, or PII in `fields`.
- [ ] Correct level: `error` for failures, `warn` for handled anomalies, `info` for business events, `debug` for local tracing.
- [ ] Errors passed via the `err` field, not interpolated into the message.
