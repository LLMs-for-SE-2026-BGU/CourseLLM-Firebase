# Running Tests

## Prerequisites

**Ensure dependencies are installed**:
```bash
npm install
```
This includes dataconnect SDK generation.


## Data Connect Tests

### Start the Firebase Data Connect Emulator:
```bash
firebase emulators:start --only dataconnect
```
The emulator should be running on port 9399.

### Run all Data Connect tests:
```bash
npm run test:dataconnect
```

### Troubleshooting

#### "Cannot prepare SQL statement" Error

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

#### Connection Errors

If tests fail with connection errors, verify:
- The emulator is running: Check `http://localhost:9399` or the Firebase Emulator UI
- Port 9399 is not in use by another process
- The emulator logs show no errors

#### Test Isolation

Each test should be independent. If you see flaky tests:
- Ensure the emulator is in a clean state
- Check for race conditions in test setup
- Verify `beforeAll` hooks are working correctly


## Storage Tests

The Storage tests focus on role-based access control (RBAC), ensuring only authorized roles (teacher/admin) can upload, update, and delete files, while unauthorized roles (student/unauthenticated) are denied these actions, all according to `storage.rules`.

### Running Storage Tests with Emulator

1. **Start the Firebase Storage and Auth Emulators**:
```bash
firebase emulators:start --only storage,auth
```
The Storage emulator should be running on port 9199, and Auth on port 9099.

2. **Run storage tests**:
```bash
npm run test:storage
```

### What the Storage Tests Do

The storage tests verify:
- Role-based file upload permissions (teacher/admin success, student/unauthenticated failure).
- Role-based file update permissions (teacher/admin success, student/unauthenticated failure).
- Role-based file deletion permissions (teacher/admin success, student/unauthenticated failure).

The tests automatically:
- Use the Storage and Auth emulators.
- Clean up test files after each test (via emulator cleanup).

## Run a specific test file:
```bash
npx playwright test --config=tests/playwright.config.ts dataconnect.spec.ts
```