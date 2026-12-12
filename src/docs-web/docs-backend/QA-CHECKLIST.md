# FOV Backend - Quality Assurance Checklist

This checklist ensures backend quality before commits and deployments.

## Pre-Commit Checklist

Run these commands before committing code:

### Code Quality
- [ ] **Linting**: `npm run lint` passes with no errors
- [ ] **Auto-fix issues**: `npm run lint:fix` applied
- [ ] **Code Review**: Manual review of changes
- [ ] **Comments**: Added for complex logic

### Testing
- [ ] **Unit Tests**: `npm test` passes with no failures
- [ ] **Coverage**: `npm run test:coverage` shows ≥ 80% of lines, and ≥ 90% on critical-path files (see the [Testing Policy](../../testing_policy.md))
- [ ] **Edge Cases**: Tests cover error scenarios
- [ ] **Mocking**: External dependencies properly mocked

### Database
- [ ] **SQL Queries**: All use parameterized queries (no string interpolation)
- [ ] **Connection**: Properly released/returned to pool
- [ ] **Null Handling**: Edge cases handled
- [ ] **No N+1**: Queries optimized

### Security
- [ ] **No Secrets**: No API keys, passwords in code
- [ ] **Input Validation**: Basic validation present
- [ ] **Error Messages**: Don't expose system details
- [ ] **CORS**: Properly configured for environment

### Documentation
- [ ] **Function Comments**: Public functions documented
- [ ] **Parameter Types**: Function parameters described
- [ ] **Return Values**: Return values documented
- [ ] **Error Handling**: Exception behavior documented

---

## Pre-Deployment Checklist

Before deploying to production:

### Code Review
- [ ] **Peer Review**: At least one approval
- [ ] **No TODOs**: Remove debug comments
- [ ] **Console Logs**: Only for important events
- [ ] **Dead Code**: Remove unused functions

### Testing
- [ ] **Full Test Suite**: `npm test` passes
- [ ] **Coverage**: Maintained or improved (≥ 80% overall, ≥ 90% on the critical path)
- [ ] **Integration Tests**: Tested with real database
- [ ] **Manual Testing**: Features tested manually

### Performance
- [ ] **No Memory Leaks**: Check with `--max-old-space-size=2048`
- [ ] **Database Queries**: Indexed and optimized
- [ ] **Response Times**: API responses < 1 second
- [ ] **Load Testing**: Tested with 100+ concurrent requests

### Security
- [ ] **Secrets Scanning**: No hardcoded credentials
- [ ] **Dependency Audit**: `npm audit` passes
- [ ] **Input Validation**: Comprehensive validation
- [ ] **Authentication**: Verified if required
- [ ] **HTTPS**: Configured in reverse proxy
- [ ] **Rate Limiting**: Implemented if needed

### Configuration
- [ ] **Environment Variables**: All required vars defined
- [ ] **Database**: Production database verified
- [ ] **Error Handling**: No stack traces in responses
- [ ] **Logging**: Structured and secure

### Deployment
- [ ] **Backup**: Database backup taken
- [ ] **Version Tag**: Git tag created
- [ ] **CHANGELOG**: Updated with version
- [ ] **Runbook**: Rollback procedure documented
- [ ] **Health Check**: Endpoint verified

---

## Continuous Integration (CI)

The GitHub Actions workflow automatically runs on push and PR:

### `.github/workflows/backend-tests.yml` triggers:

```yaml
on:
  push:
    paths:
      - "backend/**"
  pull_request:
    branches: [main, dev]
```

**Steps:**
1. Checkout code and start a PostgreSQL service container
2. Setup Node.js 22.12.0
3. Install dependencies (`npm ci`)
4. Load the database schema (`fovwebdb.sql`)
5. Run tests with coverage (`npm run test:coverage`)
6. Run PostgreSQL integration tests (`npm run test:integration`)
7. Upload coverage to Codecov and as an artifact
8. Lint code (`npm run lint`)

### Checking CI Results

**GitHub:**
1. Go to Pull Request
2. Scroll to "Checks" section
3. Review "Backend Tests & Lint" workflow
4. Green checkmark = all tests passed

**Failed CI?**
```bash
# Reproduce locally
npm run lint:fix
npm test

# Commit and push again
git add .
git commit -m "FIX: linting issues"
git push
```

---

## Test Coverage Analysis

### Current Coverage Targets

The targets are set and justified in the [Testing Policy](../../testing_policy.md#3-coverage-targets):

| Scope | Line coverage | Branch coverage |
| :--- | :--- | :--- |
| Backend, whole codebase | ≥ 80% | No target |
| Critical-path files | ≥ 90% | ≥ 80% |

The global 80% targets are enforced since December 12, 2026 by `jest.config.js` (`coverageThreshold`), the frontend `karma.conf.js` and Codecov; the reviewer checks the critical-path figures on the Codecov report of each Pull Request.

### View Coverage Report

```bash
npm run test:coverage

# Open in browser
open coverage/lcov-report/index.html
```

### Improving Coverage

**Add missing tests:**
```bash
# Identify uncovered lines
npm run test:coverage -- --verbose

# Find files with lowest coverage, critical-path files first
# Open coverage/lcov-report/index.html

# Add tests for that module
touch src/__tests__/module.test.js
```

**Example:**
```javascript
// If `getSegmentCount()` shows only 60% coverage
describe('getSegmentCount', () => {
    test('handles file system errors', () => {
        // Test error case
    });
    test('returns 0 for invalid content', () => {
        // Test edge case
    });
});
```

---

## Common QA Tasks

### Test Everything Before Commit

```bash
#!/bin/bash
# save as scripts/pre-commit.sh

echo "🧹 Fixing lint issues..."
npm run lint:fix || exit 1

echo "🧪 Running tests..."
npm test || exit 1

echo "✅ All checks passed!"
echo "Ready to commit: git add . && git commit"
```

Make executable:
```bash
chmod +x scripts/pre-commit.sh
./scripts/pre-commit.sh
```

### Generate Coverage Report

```bash
npm run test:coverage -- --coverageReporters=json-summary --coverageReporters=lcov

# Read the total line coverage
coverage_percentage=$(node -p "require('./coverage/coverage-summary.json').total.lines.pct")

echo "Coverage: ${coverage_percentage}%"
if (( $(echo "$coverage_percentage < 80" | bc -l) )); then
    echo "⚠️ Coverage below the 80% target"
    exit 1
fi
```

### Profile Performance

```bash
# With profiling
node --prof src/index.js

# Generate analysis
# Hit endpoints, then Ctrl+C
node --prof-process isolate-*.log > profiling-result.txt

# View results
cat profiling-result.txt
```

---

## Automated Quality Checks

### GitHub Branch Protection

Set up in GitHub repo settings:

**Settings → Branches → Add rule for `main`:**
- ✅ Require status checks to pass
  - `Backend Tests & Lint`
- ✅ Require branches to be up to date
- ✅ Require code review approval (1 person)
- ✅ Dismiss stale reviews
- ✅ Delete head branches

This prevents merging without passing tests and review.

### Pre-commit Hook (Local)

**Install Husky:**
```bash
npm install husky --save-dev
npx husky install
```

**Add pre-commit hook:**
```bash
npx husky add .husky/pre-commit "npm run lint && npm test"
```

Now tests run automatically before each commit.

---

## Monitoring Post-Deployment

### Health Checks

With Docker Compose, the backend port is not published: requests go through the `nginx` service on port 4200, which forwards `/api` and `/socket.io/` to the backend and everything else to the frontend.

```bash
# Check the API is responding (through nginx)
curl http://localhost:4200/api/
# Expected: {"ok":true,"api":true}

# Check the backend root route (not proxied by nginx, so run it inside the container)
docker compose exec backend node -e "fetch('http://localhost:4000/').then(r => r.text()).then(console.log)"
# Expected: {"ok":true,"message":"FOV backend running"}
```

When the backend runs outside Docker (`npm run dev`), use `http://localhost:4000/` and `http://localhost:4000/api/` directly.

### Error Monitoring

**Watch logs:**
```bash
docker compose logs -f -t backend

# Or if not containerized
tail -f ~/.pm2/logs/backend-out.log
```

**Look for:**
- ❌ Errors or exceptions
- ⚠️ Warnings about connection issues
- 🔴 Database connection failures

### Performance Monitoring

**Response time:**
```bash
# Simple request timer
time curl http://localhost:4200/api/

# Should complete in < 1 second
```

**Memory leak detection:**
```bash
# Monitor memory usage over time
watch -n 5 'ps aux | grep "node src/index"'

# Memory should remain stable, not growing infinitely
```

---

## Incident Response

### If Tests Are Failing

1. **Reproduce locally:**
   ```bash
   npm test
   ```

2. **Check recent changes:**
   ```bash
   git log -1 --stat
   git diff HEAD~1
   ```

3. **Run specific test for debugging:**
   ```bash
   npm test -- users.test.js
   npm test -- --verbose
   ```

4. **Check dependencies:**
   ```bash
   npm audit
   npm list --depth=0
   ```

5. **Revert if critical:**
   ```bash
   git revert HEAD
   git push
   ```

### If Linting Fails

```bash
npm run lint       # See issues
npm run lint:fix   # Auto-fix most
npm run lint       # Verify fixed
```

### If Coverage Drops

1. Run coverage report:
   ```bash
   npm run test:coverage
   open coverage/lcov-report/index.html
   ```

2. Identify new uncovered code
3. Write tests for those lines
4. Commit with message: `TEST: improve coverage for module-name`

---

## Resources

- [Jest Testing Guide](https://jestjs.io/docs/getting-started)
- [ESLint Rules Reference](https://eslint.org/docs/rules/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Code Coverage Best Practices](https://martinfowler.com/bliki/TestCoverage.html)

---

**Checklist Version**: 1.0  
**Last Updated**: April 2026
