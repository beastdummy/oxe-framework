# Scheduler

## Purpose

The Scheduler is the kernel component that manages timed and prioritized work across the OXE runtime. It orchestrates jobs that run on a frame, tick, or time-based schedule.

## Responsibilities

- Schedule jobs against frame, tick, and world time.
- Execute delayed and repeating jobs.
- Manage job priorities and cancellation.
- Enforce budget constraints per frame.

## Public Interfaces

- `schedule_frame_job(job, priority)`
- `schedule_tick_job(job, interval, priority)`
- `schedule_time_job(job, world_time, priority)`
- `schedule_delayed_job(job, delay, priority)`
- `schedule_repeating_job(job, interval, priority)`
- `cancel_job(job_id)`
- `query_job_status(job_id)`

## Internal Responsibilities

- Maintain priority queues for different job categories.
- Track scheduled execution times and repeat intervals.
- Manage job state and cancellation tokens.
- Enforce per-frame and per-tick budgets.

## Lifecycle

- `startup`
  - Initialize scheduling queues.
  - Register timer services.
  - Load persisted schedule state if required.
- `runtime`
  - Enqueue and execute jobs.
  - Adjust execution based on runtime budget.
  - Handle cancellations and rescheduling.
- `shutdown`
  - Stop scheduling new jobs.
  - Finalize pending jobs or persist state.
  - Clear internal queues.

## Dependencies

- Depends on the time manager for world and frame timing.
- Uses metrics for scheduling load and latency measurement.
- Coordinates with the state manager for runtime pause/resume.

## Performance Concerns

- Priority queue operations should be efficient.
- Budget enforcement must avoid expensive checks per job.
- Time and tick jobs should be batched where possible.
- Cancellation should be quick and non-blocking.

## Security Concerns

- Job registration should validate caller permissions.
- Prevent scheduling of untrusted or high-cost jobs without review.
- Enforce runtime policies to avoid denial-of-service through job spam.

## Future Evolution

- Add adaptive job throttling based on runtime load.
- Introduce hierarchical job scheduling for module groups.
- Support world-state-aware scheduling hints.

## Job Types

- `Frame jobs`
  - Execute every rendered frame or kernel heartbeat.
  - Ideal for responsive runtime updates.
- `Tick jobs`
  - Execute on a fixed tick interval.
  - Ideal for deterministic simulation steps.
- `Time jobs`
  - Execute at a specific world time.
  - Ideal for scheduled events and time-based triggers.
- `Delayed jobs`
  - Execute after a delay from scheduling.
  - Ideal for deferred work and retries.
- `Repeating jobs`
  - Execute regularly on a set interval.
  - Ideal for recurring maintenance and monitoring.

## Priority Queues

- Jobs are ordered by priority within each category.
- Higher priority jobs execute before lower priority jobs.
- The scheduler may preempt lower priority jobs if budgets are exceeded.

## Cancellation

- Jobs support cancellation tokens.
- Canceled jobs are removed from queues and do not execute.
- Cancellation is available before and during execution if supported.

## Budget Per Frame

- The scheduler tracks a budget for frame processing.
- It limits job execution to maintain stable runtime performance.
- If the budget is exhausted, remaining jobs are deferred.
- The budget may be adjusted dynamically based on runtime diagnostics.
