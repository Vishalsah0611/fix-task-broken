There is an access log at `/app/access.log` in the working directory, in Apache
combined-log style (one request per line).

Analyze it and write a JSON summary report to `/app/report.json`.

Your solution is successful when:

1. `/app/report.json` exists and contains valid JSON.
2. It has a `total_requests` field (integer) equal to the number of non-empty
   log lines in `/app/access.log`.
3. It has a `unique_ips` field (integer) equal to the number of distinct client
   IP addresses (the first field of each log line).
4. It has a `top_path` field (string) equal to the request path (e.g.
   `/index.html`) that appears most often across all requests.

No other fields are required. Do not modify `/app/access.log`.