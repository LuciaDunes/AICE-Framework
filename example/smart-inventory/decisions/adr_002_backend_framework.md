# ADR-002: Backend Framework

## Decision
Use Node.js with Express.

## Status
Accepted

## Context
The backend requires:
- REST API
- simple architecture
- fast development
- strong ecosystem

Options Considered
1. Express
2. NestJS
3. FastAPI
4. Django

## Evaluation
Express
Pros
- lightweight
- flexible
- huge ecosystem

Cons
- requires manual structure

NestJS
Pros
- structured architecture
Cons
- steeper learning curve

## Decision Rationale
Express chosen for simplicity and flexibility.

## Future Consideration
Migration to NestJS if project complexity grows.