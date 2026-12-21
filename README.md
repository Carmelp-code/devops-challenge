# Docker Service Debugging Challenge

My solution to a DevOps debugging challenge: a three-container service that didn't build, couldn't connect, failed its tests and had a red CI pipeline.

```
[ test-runner ] --HTTP--> [ nginx proxy :8080 ] --HTTP--> [ Python backend :8080 ]
```

The broken service, the tests and the backend came with the challenge. The fixes and the analysis are mine.

## What was broken

| Problem | Cause | Fix |
|---|---|---|
| Proxy image didn't build | The custom Nginx config was copied in before Nginx was installed, so the installer stopped to ask which one to keep | Install Nginx first, then copy the config |
| Proxy returned 502 | It sent requests to `127.0.0.1`, which is the proxy's own container | Route to the `backend` service name |
| Tests still failed | The proxy started before the backend was ready | Add a health check and wait for it |
| CI failed | The test script wasn't marked executable in Git | Set the executable bit |

I also moved the proxy to the smaller `nginx:alpine` image and set it to run as a non-root user.

The full write-up is in [RCA.md](RCA.md), and [AI_PROMPTS.md](AI_PROMPTS.md) describes how I used AI tools.

## Run it

Needs Docker with Compose v2.

```bash
./scripts/run-tests.sh
```

This builds the containers, runs the integration tests and cleans up afterwards.
