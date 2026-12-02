# API Contracts

Document actual endpoints as they are implemented. Do not invent API behavior in advance.

## Required contract details
For each endpoint document: method/path, purpose, authentication/authorization, request schema, response schema, validation, error codes, rate limits, side effects, idempotency, and audit/logging behavior.

## Protected job trigger
The daily blog trigger must be private/protected, validate its authorization secret safely, apply rate limits, create or enqueue a durable job, and return a job identifier quickly. It must not synchronously run slow research or generation in the HTTP request.

## Security
Validate all input on the server. Apply CSRF protections where applicable, consistent error responses, authorization checks, rate limits, output encoding, and avoid leaking stack traces or secrets.
