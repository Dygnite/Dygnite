<img src="./banner.svg" width="100%" alt="Aleksandr — DevOps &amp; Automation">

I turn release checklists into scripts. My favorite step to automate is the one right after deployment — checking that the service responds the way users expect.

### Where I focus

- **CI/CD** · Catching configuration errors before deployment.
- **Linux** · Automating routine maintenance with Bash and Python.
- **Observability** · Tracing failed requests back to the logs that explain them.

<details>
<summary><strong>From my toolbox</strong> · A post-deploy check in Bash</summary>

A redirect to a login page can make a broken health check look successful. This check expects exactly HTTP 200 and gives the service five seconds to respond.

```bash
#!/usr/bin/env bash
set -eu

url=${1:?Pass a health check URL}
status=$(curl -sS -o /dev/null -w '%{http_code}' --max-time 5 "$url")

if [[ "$status" != 200 ]]; then
  printf 'Expected HTTP 200, got %s\n' "$status" >&2
  exit 1
fi
```

This checks reachability and status. For a critical endpoint, I’d also verify the response body.

</details>
