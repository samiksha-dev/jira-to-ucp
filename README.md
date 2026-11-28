# Enterprise Campaign Deployment & Integration Platform

## Project Overview

A full-stack integration platform designed to automate
the extraction, mapping, validation and transfer of
campaign properties from Jira to a simulated UCP
deployment portal.

## Problem Statement

Developers manually extract campaign properties from
Jira tickets and enter them into individual fields
in the UCP portal before deployment.

This manual process is time-consuming and prone to
data entry errors.

## Proposed Solution

Build a browser extension supported by a centralized
Go backend to automate campaign property extraction,
mapping, validation and field population.

## Planned Technology Stack

- Frontend: React, TypeScript, Redux Toolkit
- Browser Extension: Chrome Extension APIs
- Backend: Go (net/http)
- Database: PostgreSQL (pgx)
- Caching: Redis
- API Testing: Postman
- Containerization: Docker
- CI/CD: GitHub Actions
- Version Control: Git and GitHub

## Project Status

Under active development.

## Development Environment

Independent portfolio implementation using simulated
Jira and UCP systems.