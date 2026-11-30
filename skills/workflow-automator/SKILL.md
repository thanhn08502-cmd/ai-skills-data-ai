---
name: workflow-automator
description: >-
  Use this skill when automating repetitive file processing, API integrations, webhooks,
  scheduled tasks, batch scripts (Python, PowerShell, Node.js), or no-code/n8n workflows.
  Kích hoạt khi cần tự động hóa công việc lặp lại, viết script xử lý hàng loạt, tích hợp API/webhook hoặc tạo quy trình automation.
---

# Workflow Automator

Build reliable, idempotent, maintainable automations that save time safely and fail loudly when something goes wrong.

## Workflow

1. **Map the Manual Process**
   - Document trigger (manual, schedule, webhook, file event), inputs, transformations, side effects, and desired outputs.
   - Identify failure points (rate limits, missing files, flaky APIs, partial runs).
2. **Design for Safety & Idempotency**
   - Make scripts safe to re-run without duplicating records, overwriting good data, or charging twice.
   - Support a `--dry-run` (or preview) mode for destructive or bulk operations (renaming, deleting, sending messages).
   - Keep credentials/tokens in environment variables or secret stores—never hardcode secrets in scripts.
3. **Implement Cleanly**
   - Add input validation, structured logging (timestamp, item processed, success/error reason), and bounded retries with exponential backoff for transient network errors.
   - Keep configuration (paths, URLs, thresholds) separated from logic.
4. **Verify & Document**
   - Test on a small sample dataset first, then inspect outputs and error handling.
   - Provide exact run instructions, prerequisites, and scheduling setup (Windows Task Scheduler, cron, or GitHub Actions).
