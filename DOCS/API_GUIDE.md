# OXE API Guide

## Purpose

This document explains how public APIs should be designed and documented in OXE.

## API Patterns

- Use exports for stable service interfaces.
- Use events for decoupled notifications.
- Use callbacks for request/response workflows.

## API Requirements

- Document input/output contracts.
- Validate arguments at API boundaries.
- Keep data payloads explicit and versioned.
