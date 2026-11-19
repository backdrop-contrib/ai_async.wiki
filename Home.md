## AI Async

AI Async runs callbacks in another PHP request and stores job status so a
module can check for a result later. Install and enable it alongside AI on
PHP 8.2 or later.

## Integrate a job

1. Register a named callback with `hook_ai_async_callbacks()`. Have it accept
   one data array and return a JSON-encodable result.
2. Call `ai_async_submit($callback, $data)` and retain the returned job ID.
   Pass serializable values. Use entity IDs to reload saved data in the worker.
3. Use `ai_async_get_job($job_id)` in PHP. For browser polling, use
   `ai/async/status/JOB_ID` as the signed-in account that submitted the job.

Jobs progress through `pending` and `processing` to `complete` or `error`.
The worker first tries a loopback HTTP request. Cron can process pending jobs
older than 60 seconds if that trigger fails. Cron also purges completed and
failed jobs older than one hour.

## Troubleshooting

- A submission that returns `FALSE` may have an unregistered callback or
  objects in its data. Check the `ai_async` watchdog entries.
- For stuck pending jobs, check whether the site can reach itself over HTTP
  and whether Backdrop cron runs.
- If browser polling is denied, verify that the current signed-in account owns
  the job. If a finished job has disappeared, check its age.
