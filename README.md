# Run the rental app

1. Open PowerShell and start the SSH tunnel. Leave this window open.

   ```powershell
   ssh -i "$env:USERPROFILE\.ssh\id_ed25519" -p 20190 -N `
     -o ServerAliveInterval=30 `
     -o ServerAliveCountMax=3 `
     -L 3307:127.0.0.1:3306 `
     -L 3308:10.20.200.179:3306 `
     -L 3309:10.20.200.180:3306 `
     root@103.231.240.136
   ```

2. Open another PowerShell window at the repository root. Make sure the root `.env` has the database settings, including `NODE0_PORT=3307`, `NODE1_PORT=3308`, and `NODE2_PORT=3309`. Install dependencies once.

   ```powershell
   npm ci --prefix backend
   ```

3. Start the app. This example starts Central.

   ```powershell
   $env:APP_NODE_ID = 'node0'
   $env:PORT = '3001'
   node .\backend\src\server.js
   ```

   To run more than one node, repeat step 3 in a separate PowerShell window for each node.

   | Node | `APP_NODE_ID` | `PORT` | Open in your browser |
   | --- | --- | --- | --- |
   | Central | `node0` | `3001` | http://localhost:3001 |
   | Store 1 | `node1` | `3002` | http://localhost:3002 |
   | Store 2 | `node2` | `3003` | http://localhost:3003 |

## Run the tests

From the repository root, run all seven cases three times each with in-memory test databases:

```powershell
$env:EVAL_MODE = 'mock'
npm --prefix backend test
```

For a live run, keep the MySQL SSH tunnel open and use the configured root `.env`. The tests start their own Express instances, create temporary rentals, and remove them afterward.

```powershell
$env:EVAL_MODE = 'live'
$env:EVAL_LOG = Join-Path (Get-Location) "evaluation-live-$(Get-Date -Format yyyyMMdd-HHmmss).jsonl"
npm --prefix backend test
```

View the summary or the timeline for one case:

```powershell
npm --prefix backend run test:report -- $env:EVAL_LOG
npm --prefix backend run test:report -- $env:EVAL_LOG --case F2
```

Tests use Store 1 by default. Set `EVAL_SHARD` to `node2` for Store 2, or `EVAL_CASE` to one of `C1`–`C3` or `F1`–`F4` to run a single case. See the [evaluation guide](backend/tests/README.md) for the case list and live database requirements.
