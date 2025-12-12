# Running Data Connect Tests

## Prerequisites

1. **Ensure dependencies are installed**:
```bash
npm install
```
This includes dataconnect SDK generation.

2. **Start the Firebase Data Connect Emulator**:
```bash
firebase emulators:start --only dataconnect
```
The emulator should be running on port 9399.


## Running Tests

### Run all Data Connect tests:
```bash
npm run test:dataconnect
```


### Run a specific test file:
```bash
npx playwright test --config=tests/playwright.config.ts dataconnect.spec.ts
```

## Troubleshooting

### "Cannot prepare SQL statement" Error

If you see this error:
```
DataConnectError: Cannot prepare SQL statement
pq: unexpected message 'E'; expected ReadyForQuery
```

**Solution**: Restart the Data Connect emulator:
1. Stop the emulator (Ctrl+C)
2. Clear the emulator data (optional but recommended):
   ```bash
   rm -rf dataconnect/.dataconnect/pgliteData
   ```
3. Start the emulator again:
   ```bash
   firebase emulators:start --only dataconnect
   ```

### Connection Errors

If tests fail with connection errors, verify:
- The emulator is running: Check `http://localhost:9399` or the Firebase Emulator UI
- Port 9399 is not in use by another process
- The emulator logs show no errors

### Test Isolation

Each test should be independent. If you see flaky tests:
- Ensure the emulator is in a clean state
- Check for race conditions in test setup
- Verify `beforeAll` hooks are working correctly
