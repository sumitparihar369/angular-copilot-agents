# API Rules

## Http Calls

* All HTTP calls belong in services.
* Never call HttpClient from components.

## Error Handling

* Handle API errors.
* Return meaningful messages.

## Interceptors

* Use interceptors for:

  * Authentication
  * Logging
  * Global Error Handling

## Response Format

Expected Response:

{
success: boolean;
data: unknown;
message: string;
}

## Security

* Never expose secrets.
* Never hardcode tokens.
