# 🎯 Top 5 Critical Issues - Ready to Assign

> **Purpose:** These are the 5 most impactful issues in the WalletWise repository that need immediate attention. Each is formatted as a complete GitHub issue ready to be raised and assigned.

---

## 📋 Issue Overview

| # | Issue | Priority | Effort | Skills Required |
|---|-------|----------|--------|-----------------|
| 1 | Add LICENSE file | 🔴 Critical | 🟢 Low (15 min) | Documentation |
| 2 | Set up comprehensive testing infrastructure | 🔴 Critical | 🔴 High (20-30 hrs) | Testing, Jest, React Testing Library |
| 3 | Implement CI/CD pipeline with GitHub Actions | 🔴 Critical | 🟡 Medium (6-8 hrs) | DevOps, GitHub Actions, YAML |
| 4 | Update vulnerable dependencies | 🔴 Critical | 🟡 Medium (4-6 hrs) | npm, dependency management |
| 5 | Add Docker support for development | 🔴 Critical | 🟡 Medium (6-8 hrs) | Docker, docker-compose |

---

# Issue #1: Add LICENSE File

## 📌 Priority: 🔴 CRITICAL

## 🐛 Problem
The repository claims to use the MIT License (shown in README badges), but there is **no LICENSE file** in the repository root. This creates legal ambiguity and violates open-source best practices.

## 💥 Impact
- **Legal Risk:** Contributors and users have no legal clarity on usage rights
- **Cannot be legally forked or redistributed** by others
- **Blocks open-source adoption** - many organizations won't use unlicensed code
- **Violates GitHub community standards**
- **Missing from recommended open-source files**

## 🎯 Acceptance Criteria
- [ ] LICENSE file exists in repository root
- [ ] File contains the complete MIT License text
- [ ] Copyright holder name is specified (current maintainer)
- [ ] Year is set to 2026 (or appropriate year)
- [ ] File is committed to main branch
- [ ] README badge correctly points to LICENSE file

## ✅ Proposed Solution

1. **Create LICENSE file** in repository root
2. **Use MIT License template:**
   ```
   MIT License

   Copyright (c) 2026 [Project Maintainer Name]

   Permission is hereby granted, free of charge, to any person obtaining a copy
   of this software and associated documentation files (the "Software"), to deal
   in the Software without restriction, including without limitation the rights
   to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
   copies of the Software, and to permit persons to whom the Software is
   furnished to do so, subject to the following conditions:

   The above copyright notice and this permission notice shall be included in all
   copies or substantial portions of the Software.

   THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
   IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
   FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
   AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
   LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
   OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
   SOFTWARE.
   ```

3. **Verify** README badges correctly reference the LICENSE

## 📊 Effort Estimate
- **Time:** 10-15 minutes
- **Difficulty:** 🟢 Easy
- **Type:** Documentation

## 🎓 Skills Required
- Basic Git knowledge
- Understanding of open-source licenses
- No coding required

## 🏷️ Labels
`documentation`, `high priority`, `legal`, `good first issue`

## 📚 Resources
- [MIT License Template](https://opensource.org/licenses/MIT)
- [GitHub Licensing Guide](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
- [Choose a License](https://choosealicense.com/licenses/mit/)

---

# Issue #2: Set Up Comprehensive Testing Infrastructure

## 📌 Priority: 🔴 CRITICAL

## 🐛 Problem
The WalletWise repository has **ZERO automated tests**. No unit tests, integration tests, or end-to-end tests exist. The only testing is a manual `test-backend.js` script.

**Current State:**
- ❌ Backend: No Jest/Mocha/Chai tests
- ❌ Frontend: No React Testing Library or Jest tests
- ❌ No test scripts configured in package.json
- ❌ No test coverage reporting
- ❌ No test documentation

## 💥 Impact
- **No quality assurance** - bugs go undetected until production
- **High risk of regressions** when making changes
- **Difficult to refactor** with confidence
- **Cannot safely accept contributions** without manual testing
- **No code coverage metrics** to guide development
- **Blocks CI/CD implementation** (no tests to run)

## 🎯 Acceptance Criteria

### Backend Tests
- [ ] Jest configured and working
- [ ] Test scripts added to package.json (`npm test`, `npm run test:watch`, `npm run test:coverage`)
- [ ] Unit tests for at least 3 critical controllers (auth, transaction, budget)
- [ ] Unit tests for all models (User, Transaction, Budget, etc.)
- [ ] Unit tests for middleware (auth, rateLimiter, validate)
- [ ] Test coverage above 60% (aiming for 70%+)
- [ ] Tests run successfully with `npm test`

### Frontend Tests
- [ ] React Testing Library + Jest configured
- [ ] Test scripts added to package.json
- [ ] Unit tests for at least 5 critical components (Login, Signup, Dashboard, etc.)
- [ ] Integration tests for key user flows (login, add expense, view budget)
- [ ] Mock API calls properly
- [ ] Test coverage above 60%
- [ ] Tests run successfully with `npm test`

### Documentation
- [ ] Testing guide added to documentation
- [ ] Instructions for running tests
- [ ] Instructions for writing new tests
- [ ] Coverage reporting explained

## ✅ Proposed Solution

### Phase 1: Backend Testing (12-15 hours)

1. **Install dependencies:**
   ```bash
   cd backend
   npm install --save-dev jest @types/jest supertest mongodb-memory-server
   ```

2. **Configure Jest** in `backend/package.json`:
   ```json
   {
     "scripts": {
       "test": "jest",
       "test:watch": "jest --watch",
       "test:coverage": "jest --coverage"
     },
     "jest": {
       "testEnvironment": "node",
       "coveragePathIgnorePatterns": ["/node_modules/"]
     }
   }
   ```

3. **Create test structure:**
   ```
   backend/
   ├── __tests__/
   │   ├── controllers/
   │   │   ├── authController.test.js
   │   │   ├── transactionController.test.js
   │   │   └── budgetController.test.js
   │   ├── models/
   │   │   ├── User.test.js
   │   │   └── Transaction.test.js
   │   └── middleware/
   │       └── auth.test.js
   ```

4. **Write tests** for critical paths:
   - Auth: Register, login, token refresh
   - Transactions: Create, read, update, delete
   - Budget: Set budget, track spending
   - Middleware: Token verification, validation

5. **Set up MongoDB Memory Server** for isolated testing

### Phase 2: Frontend Testing (8-10 hours)

1. **Install dependencies:**
   ```bash
   cd frontend
   npm install --save-dev @testing-library/react @testing-library/jest-dom @testing-library/user-event
   ```

2. **Configure test scripts** in `frontend/package.json`

3. **Create test structure:**
   ```
   frontend/src/
   ├── __tests__/
   │   ├── components/
   │   │   ├── Login.test.js
   │   │   ├── Signup.test.js
   │   │   └── Dashboard.test.js
   │   └── pages/
   │       └── AddExpense.test.js
   ```

4. **Write tests:**
   - Component rendering tests
   - User interaction tests
   - Form submission tests
   - API call mocking
   - Route protection tests

5. **Set up MSW (Mock Service Worker)** for API mocking

### Phase 3: Documentation (2-3 hours)

1. Create `TESTING.md` with:
   - How to run tests
   - How to write new tests
   - Testing best practices
   - Coverage expectations

## 📊 Effort Estimate
- **Total Time:** 20-30 hours
- **Backend:** 12-15 hours
- **Frontend:** 8-10 hours
- **Documentation:** 2-3 hours
- **Difficulty:** 🔴 High (requires testing expertise)

## 🎓 Skills Required
- **Required:**
  - Jest testing framework
  - Writing unit and integration tests
  - Mocking and stubbing
  - Node.js/Express testing (Supertest)
  - React Testing Library
  - Understanding of testing best practices

- **Nice to have:**
  - MongoDB Memory Server
  - MSW (Mock Service Worker)
  - Test coverage tools
  - TDD/BDD methodologies

## 🏷️ Labels
`testing`, `high priority`, `enhancement`, `help wanted`

## 📚 Resources
- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Supertest for API Testing](https://github.com/visionmedia/supertest)
- [MongoDB Memory Server](https://github.com/nodkz/mongodb-memory-server)
- [Testing Best Practices](https://testingjavascript.com/)

## 💡 Notes
- Can be broken into smaller issues if needed
- Should be done before implementing CI/CD (Issue #3)
- Consider pairing with an experienced tester for knowledge transfer

---

# Issue #3: Implement CI/CD Pipeline with GitHub Actions

## 📌 Priority: 🔴 CRITICAL

## 🐛 Problem
The repository has **no CI/CD pipeline**. There are no automated checks when pull requests are created, no automated testing, no automated builds, and no automated deployments.

**Current State:**
- ❌ No GitHub Actions workflows
- ❌ No automated testing on PRs
- ❌ No automated linting
- ❌ No automated security scans
- ❌ No build verification
- ❌ No deployment automation

## 💥 Impact
- **Breaking changes can be merged** without detection
- **No quality gate** for pull requests
- **Manual review burden** on maintainers
- **Higher risk of bugs** reaching production
- **No automated security checks**
- **Slow feedback loop** for contributors
- **Manual deployment process** (error-prone)

## 🎯 Acceptance Criteria

### Required Workflows
- [ ] **Test workflow** that runs on every PR and push to main
  - Runs backend tests
  - Runs frontend tests
  - Reports coverage
  - Fails PR if tests fail

- [ ] **Lint workflow** that checks code quality
  - Runs ESLint on backend and frontend
  - Checks code formatting
  - Fails PR if linting fails

- [ ] **Build workflow** that verifies builds succeed
  - Builds backend successfully
  - Builds frontend successfully
  - Caches dependencies for speed

- [ ] **Security workflow** that scans for vulnerabilities
  - Runs npm audit
  - Scans for secrets in code
  - Reports security issues

### Configuration
- [ ] Workflows defined in `.github/workflows/`
- [ ] Status checks required before merge
- [ ] PR templates updated to reference CI
- [ ] Documentation updated with CI/CD info
- [ ] All workflows passing on main branch

## ✅ Proposed Solution

### Step 1: Create Workflow Files

Create `.github/workflows/` directory with the following workflows:

#### 1. `test.yml` - Run Tests
```yaml
name: Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  backend-test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: backend/package-lock.json
    
    - name: Install dependencies
      working-directory: ./backend
      run: npm ci
    
    - name: Run tests
      working-directory: ./backend
      run: npm test
    
    - name: Generate coverage
      working-directory: ./backend
      run: npm run test:coverage
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        directory: ./backend/coverage

  frontend-test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: frontend/package-lock.json
    
    - name: Install dependencies
      working-directory: ./frontend
      run: npm ci
    
    - name: Run tests
      working-directory: ./frontend
      run: npm test -- --coverage --watchAll=false
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        directory: ./frontend/coverage
```

#### 2. `lint.yml` - Code Quality
```yaml
name: Lint

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  backend-lint:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: backend/package-lock.json
    
    - name: Install dependencies
      working-directory: ./backend
      run: npm ci
    
    - name: Run ESLint
      working-directory: ./backend
      run: npm run lint

  frontend-lint:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: frontend/package-lock.json
    
    - name: Install dependencies
      working-directory: ./frontend
      run: npm ci
    
    - name: Run ESLint
      working-directory: ./frontend
      run: npm run lint
```

#### 3. `security.yml` - Security Checks
```yaml
name: Security

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 0'  # Weekly

jobs:
  npm-audit:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Audit backend dependencies
      working-directory: ./backend
      run: npm audit --audit-level=moderate
    
    - name: Audit frontend dependencies
      working-directory: ./frontend
      run: npm audit --audit-level=moderate

  secret-scan:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
      with:
        fetch-depth: 0
    
    - name: TruffleHog Secret Scan
      uses: trufflesecurity/trufflehog@main
      with:
        path: ./
        base: main
        head: HEAD
```

#### 4. `build.yml` - Build Verification
```yaml
name: Build

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  backend-build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: backend/package-lock.json
    
    - name: Install dependencies
      working-directory: ./backend
      run: npm ci
    
    - name: Verify backend
      working-directory: ./backend
      run: npm run build || echo "No build script, OK"

  frontend-build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
        cache-dependency-path: frontend/package-lock.json
    
    - name: Install dependencies
      working-directory: ./frontend
      run: npm ci
    
    - name: Build frontend
      working-directory: ./frontend
      run: npm run build
```

### Step 2: Update package.json Scripts

Ensure both `backend/package.json` and `frontend/package.json` have:
```json
{
  "scripts": {
    "test": "jest",
    "test:coverage": "jest --coverage",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix"
  }
}
```

### Step 3: Configure Branch Protection

In GitHub repository settings, enable:
- Require status checks before merge
- Require all tests to pass
- Require lint to pass
- Require build to pass

### Step 4: Documentation

Update README.md with CI badges:
```markdown
[![Test](https://github.com/nikhi0201/WalletWise/workflows/Test/badge.svg)](https://github.com/nikhi0201/WalletWise/actions)
[![Lint](https://github.com/nikhi0201/WalletWise/workflows/Lint/badge.svg)](https://github.com/nikhi0201/WalletWise/actions)
[![Security](https://github.com/nikhi0201/WalletWise/workflows/Security/badge.svg)](https://github.com/nikhi0201/WalletWise/actions)
```

## 📊 Effort Estimate
- **Time:** 6-8 hours
- **Difficulty:** 🟡 Medium
- **Type:** DevOps

## 🎓 Skills Required
- **Required:**
  - GitHub Actions basics
  - YAML syntax
  - Understanding of CI/CD concepts
  - npm and Node.js knowledge

- **Nice to have:**
  - Experience with other CI systems
  - Docker knowledge (for advanced workflows)
  - Security scanning tools experience

## 🏷️ Labels
`devops`, `high priority`, `enhancement`, `ci/cd`

## 📚 Resources
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Actions for Node.js](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-nodejs)
- [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Branch Protection Rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

## 💡 Notes
- **Depends on Issue #2** (testing infrastructure must exist first)
- Start with test workflow, then add others
- Can implement workflows incrementally
- Consider adding Dependabot for automated dependency updates

---

# Issue #4: Update Vulnerable Dependencies

## 📌 Priority: 🔴 CRITICAL

## 🐛 Problem
Multiple dependencies in both backend and frontend are **significantly outdated** and may contain known security vulnerabilities. Some are 1-2 major versions behind the latest stable releases.

**Critical Outdated Dependencies:**

### Backend
- `express`: 4.22.1 → **5.2.1** (Major version behind)
- `mongoose`: 7.8.8 → **9.2.1** (2 major versions behind)
- `dotenv`: 16.6.1 → **17.3.1** (Major version behind)
- `nodemailer`: 6.10.1 → **8.0.1** (2 major versions behind)
- `zod`: 3.25.76 → **4.3.6** (Major version behind)
- `bcryptjs`: 2.4.3 → **3.0.3** (Major version behind)
- `cors`: 2.8.5 → **2.8.6** (Patch update)

### Frontend
- `react-scripts`: 5.0.1 (Create React App is in maintenance mode)

## 💥 Impact
- **Security vulnerabilities** in older versions
- **Missing bug fixes** and performance improvements
- **Potential compatibility issues** with other packages
- **Technical debt accumulation**
- **Blocked from using new features**
- **May fail security audits**

## 🎯 Acceptance Criteria
- [ ] Run `npm audit` on both backend and frontend
- [ ] Review audit report and prioritize vulnerabilities
- [ ] Update all critical and high-severity vulnerabilities
- [ ] Update dependencies incrementally (test after each major update)
- [ ] All tests pass after updates
- [ ] Application still functions correctly
- [ ] Document any breaking changes
- [ ] Update package-lock.json files
- [ ] No high or critical vulnerabilities remaining

## ✅ Proposed Solution

### Phase 1: Audit Current State (30 min)

```bash
# Backend audit
cd backend
npm audit
npm audit --json > audit-backend.json

# Frontend audit
cd frontend
npm audit
npm audit --json > audit-frontend.json
```

### Phase 2: Update Backend Dependencies (2-3 hours)

**Strategy:** Update incrementally, test after each major change

#### Step 1: Patch and Minor Updates (Low Risk)
```bash
cd backend
npm update  # Updates to latest within semver range
npm audit fix  # Auto-fix vulnerabilities
npm test  # Verify tests still pass
```

#### Step 2: Major Updates (Higher Risk - Do One at a Time)

**Express 4 → 5:**
```bash
npm install express@5
# Test thoroughly - Express 5 has breaking changes
# Review: https://expressjs.com/en/guide/migrating-5.html
npm test
```

**Mongoose 7 → 9:**
```bash
# Update to v8 first
npm install mongoose@8
npm test

# Then to v9
npm install mongoose@9
npm test
# Review: https://mongoosejs.com/docs/migrating_to_9.html
```

**Other Major Updates:**
```bash
npm install dotenv@latest
npm install nodemailer@latest
npm install zod@latest
npm install bcryptjs@latest
npm test
```

#### Step 3: Verify and Lock
```bash
npm install  # Regenerate package-lock.json
npm audit  # Should show no critical/high vulnerabilities
npm test
```

### Phase 3: Update Frontend Dependencies (1-2 hours)

#### Option A: Stay with CRA (Short-term)
```bash
cd frontend
npm update
npm audit fix
npm test
npm run build  # Verify build works
```

#### Option B: Migrate to Vite (Long-term, Recommended)
This is a larger effort but recommended since CRA is no longer actively maintained.
- Create separate issue for Vite migration
- Mark as future enhancement

### Phase 4: Enable Automated Dependency Updates (1 hour)

Create `.github/dependabot.yml`:
```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/backend"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5
    reviewers:
      - "maintainer-username"
    labels:
      - "dependencies"
      - "backend"

  - package-ecosystem: "npm"
    directory: "/frontend"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5
    reviewers:
      - "maintainer-username"
    labels:
      - "dependencies"
      - "frontend"
```

### Phase 5: Documentation (30 min)

Update documentation with:
- Dependency update process
- How to handle breaking changes
- Testing requirements before merging updates

## 📊 Effort Estimate
- **Time:** 4-6 hours
- **Audit:** 30 minutes
- **Backend updates:** 2-3 hours
- **Frontend updates:** 1-2 hours
- **Dependabot setup:** 1 hour
- **Difficulty:** 🟡 Medium
- **Type:** Maintenance, Security

## 🎓 Skills Required
- **Required:**
  - npm and package.json understanding
  - Reading release notes and migration guides
  - Understanding semantic versioning
  - Testing and verification skills

- **Nice to have:**
  - Experience with major framework migrations
  - Understanding of breaking changes in Node.js ecosystem
  - Security vulnerability assessment

## 🏷️ Labels
`dependencies`, `security`, `high priority`, `maintenance`

## 📚 Resources
- [npm audit Documentation](https://docs.npmjs.com/cli/v8/commands/npm-audit)
- [Express 5 Migration Guide](https://expressjs.com/en/guide/migrating-5.html)
- [Mongoose 9 Migration Guide](https://mongoosejs.com/docs/migrating_to_9.html)
- [Dependabot Documentation](https://docs.github.com/en/code-security/dependabot)
- [Snyk Vulnerability Database](https://snyk.io/vuln/)

## ⚠️ Important Notes
- **DO NOT** update all at once - test incrementally
- **Express 5** has breaking changes - review carefully
- **Mongoose 9** has deprecations - check your queries
- **Always run tests** after each major update
- **Consider creating a separate branch** for this work
- **May need to update code** for breaking changes

## 🔄 Testing Checklist
After updates, verify:
- [ ] Backend server starts without errors
- [ ] Authentication works (login, register, token refresh)
- [ ] Database operations work (CRUD)
- [ ] API endpoints respond correctly
- [ ] Frontend builds successfully
- [ ] Frontend connects to backend
- [ ] All existing functionality works
- [ ] No console errors

---

# Issue #5: Add Docker Support for Development

## 📌 Priority: 🔴 CRITICAL

## 🐛 Problem
Setting up WalletWise for development requires **manual installation** of Node.js, MongoDB, and configuration of environment variables. This creates:

**Current Pain Points:**
- ❌ Inconsistent development environments across developers
- ❌ Manual MongoDB installation and configuration
- ❌ "Works on my machine" syndrome
- ❌ Difficult onboarding for new contributors
- ❌ No isolated testing environment
- ❌ Manual database seeding for testing

## 💥 Impact
- **High barrier to entry** for new contributors
- **Setup takes 30-60 minutes** manually
- **Environment inconsistencies** lead to bugs
- **Difficult to replicate production** locally
- **Cannot easily test database migrations**
- **No standardized development workflow**

## 🎯 Acceptance Criteria

### Docker Files
- [ ] `docker-compose.yml` in repository root
- [ ] `Dockerfile` for backend service
- [ ] `Dockerfile` for frontend service
- [ ] `.dockerignore` files for both services
- [ ] MongoDB service configured in docker-compose

### Functionality
- [ ] `docker-compose up` starts entire stack (frontend + backend + MongoDB)
- [ ] Hot reloading works for both frontend and backend
- [ ] Environment variables properly configured
- [ ] MongoDB data persists between restarts (volumes)
- [ ] Ports properly exposed (Frontend: 3000, Backend: 5000, MongoDB: 27017)
- [ ] Services can communicate with each other

### Documentation
- [ ] Docker setup instructions in README
- [ ] Environment variable configuration guide
- [ ] Troubleshooting section for common Docker issues
- [ ] Commands for common operations (logs, shell access, cleanup)

### Developer Experience
- [ ] Single command to start development environment
- [ ] Easy to reset/clean database
- [ ] Logs accessible and readable
- [ ] No conflicts with existing local installations

## ✅ Proposed Solution

### File Structure
```
WalletWise/
├── docker-compose.yml
├── .dockerignore
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── ...
└── frontend/
    ├── Dockerfile
    ├── .dockerignore
    └── ...
```

### 1. Create `docker-compose.yml` (Root)

```yaml
version: '3.8'

services:
  # MongoDB Database
  mongodb:
    image: mongo:7
    container_name: walletwise-mongodb
    restart: unless-stopped
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password123
      MONGO_INITDB_DATABASE: walletwise
    volumes:
      - mongodb_data:/data/db
      - ./backend/scripts/init-mongo.js:/docker-entrypoint-initdb.d/init-mongo.js:ro
    networks:
      - walletwise-network

  # Backend Service
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: walletwise-backend
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      NODE_ENV: development
      PORT: 5000
      MONGODB_URI: mongodb://admin:password123@mongodb:27017/walletwise?authSource=admin
      JWT_ACCESS_SECRET: dev-access-secret-change-in-production
      JWT_REFRESH_SECRET: dev-refresh-secret-change-in-production
      JWT_ACCESS_EXPIRES: 15m
      JWT_REFRESH_EXPIRES: 7d
      FRONTEND_URL: http://localhost:3000
      BACKEND_URL: http://localhost:5000
    volumes:
      - ./backend:/app
      - /app/node_modules
    depends_on:
      - mongodb
    networks:
      - walletwise-network
    command: npm run dev

  # Frontend Service
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: walletwise-frontend
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      REACT_APP_API_URL: http://localhost:5000
      WATCHPACK_POLLING: true
    volumes:
      - ./frontend:/app
      - /app/node_modules
    depends_on:
      - backend
    networks:
      - walletwise-network
    command: npm start

volumes:
  mongodb_data:
    driver: local

networks:
  walletwise-network:
    driver: bridge
```

### 2. Create `backend/Dockerfile`

```dockerfile
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy application code
COPY . .

# Expose port
EXPOSE 5000

# Start application (overridden by docker-compose)
CMD ["npm", "run", "dev"]
```

### 3. Create `frontend/Dockerfile`

```dockerfile
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Start application (overridden by docker-compose)
CMD ["npm", "start"]
```

### 4. Create `backend/.dockerignore`

```
node_modules
npm-debug.log
.env
.env.*
!.env.example
.git
.gitignore
*.md
.DS_Store
coverage
.vscode
.idea
logs
*.log
tmp
temp
```

### 5. Create `frontend/.dockerignore`

```
node_modules
npm-debug.log
build
.git
.gitignore
*.md
.DS_Store
.vscode
.idea
.env.local
.env.development.local
.env.test.local
.env.production.local
```

### 6. Create Root `.dockerignore`

```
node_modules
.git
.gitignore
*.md
!README.md
.env
.env.*
!.env.example
.DS_Store
.vscode
.idea
```

### 7. Update README.md

Add Docker setup section:

```markdown
## 🐳 Docker Setup (Recommended)

### Prerequisites
- Docker Desktop installed
- Docker Compose v2.0+

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/nikhi0201/WalletWise.git
   cd WalletWise
   ```

2. **Start all services**
   ```bash
   docker-compose up
   ```

3. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000
   - MongoDB: localhost:27017

### Docker Commands

**Start services**
```bash
docker-compose up
```

**Start in background**
```bash
docker-compose up -d
```

**Stop services**
```bash
docker-compose down
```

**View logs**
```bash
docker-compose logs -f
docker-compose logs backend
docker-compose logs frontend
```

**Rebuild after changes**
```bash
docker-compose up --build
```

**Access container shell**
```bash
docker-compose exec backend sh
docker-compose exec frontend sh
docker-compose exec mongodb mongosh
```

**Clean everything (including data)**
```bash
docker-compose down -v
```

### Troubleshooting

**Port already in use:**
- Stop services using ports 3000, 5000, or 27017
- Or change ports in docker-compose.yml

**Hot reload not working:**
- Ensure volumes are properly mounted
- Try `WATCHPACK_POLLING=true` environment variable

**MongoDB connection issues:**
- Wait 30 seconds for MongoDB to initialize
- Check logs: `docker-compose logs mongodb`
```

### 8. Create MongoDB Init Script

Create `backend/scripts/init-mongo.js`:

```javascript
// MongoDB initialization script
db = db.getSiblingDB('walletwise');

// Create indexes for better performance
db.users.createIndex({ email: 1 }, { unique: true });
db.transactions.createIndex({ userId: 1, date: -1 });
db.budgets.createIndex({ userId: 1, month: 1, year: 1 });

print('MongoDB initialized successfully!');
```

## 📊 Effort Estimate
- **Time:** 6-8 hours
- **Docker setup:** 3-4 hours
- **Testing and debugging:** 2-3 hours
- **Documentation:** 1-2 hours
- **Difficulty:** 🟡 Medium
- **Type:** DevOps, Infrastructure

## 🎓 Skills Required
- **Required:**
  - Docker basics (images, containers, volumes)
  - Docker Compose fundamentals
  - Understanding of networking and ports
  - Basic YAML syntax

- **Nice to have:**
  - Docker multi-stage builds
  - Container orchestration concepts
  - MongoDB administration
  - Environment variable management

## 🏷️ Labels
`devops`, `high priority`, `enhancement`, `docker`, `good first issue`

## 📚 Resources
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Node.js Docker Best Practices](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md)
- [MongoDB Docker Image](https://hub.docker.com/_/mongo)
- [Docker for Developers Tutorial](https://docker-curriculum.com/)

## 💡 Additional Enhancements (Optional)
- Add health checks to services
- Create separate docker-compose.yml for production
- Add database seeding script
- Configure MongoDB replica set for testing
- Add Redis for session storage
- Create Makefile for common commands

## 🔄 Testing Checklist
After implementation, verify:
- [ ] `docker-compose up` starts all services
- [ ] Frontend accessible at http://localhost:3000
- [ ] Backend API responds at http://localhost:5000
- [ ] MongoDB accepting connections
- [ ] Hot reload works for code changes
- [ ] Database data persists after restart
- [ ] Logs are readable and useful
- [ ] Can register and login successfully
- [ ] Can create transactions
- [ ] Services restart automatically on crash

---

## 📝 How to Use These Issues

### For Repository Owners:

1. **Copy each issue** to GitHub Issues
2. **Add appropriate labels** (provided in each issue)
3. **Assign priority** based on your project timeline
4. **Tag potential contributors** who might be interested
5. **Set milestones** (e.g., "v1.1 - Infrastructure")

### For Contributors:

1. **Pick an issue** that matches your skill level
2. **Comment on the issue** to express interest
3. **Wait for assignment** before starting work
4. **Fork the repository** and create a feature branch
5. **Follow the proposed solution** as a guide
6. **Submit a PR** when complete with:
   - Link to the issue
   - Description of changes
   - Testing performed
   - Screenshots (if applicable)

### Assignment Recommendations:

| Issue | Best For | Team Size |
|-------|----------|-----------|
| #1 (LICENSE) | First-time contributors, documentation writers | 1 person |
| #2 (Testing) | Experienced developers, QA engineers | 2-3 people |
| #3 (CI/CD) | DevOps engineers, experienced contributors | 1-2 people |
| #4 (Dependencies) | Mid-level developers, maintainers | 1 person |
| #5 (Docker) | DevOps engineers, infrastructure specialists | 1-2 people |

---

## 🎯 Priority Order for Implementation

1. **Issue #1** (LICENSE) - Do this first (15 minutes)
2. **Issue #2** (Testing) - Foundation for quality
3. **Issue #3** (CI/CD) - Depends on #2
4. **Issue #4** (Dependencies) - Can be done in parallel
5. **Issue #5** (Docker) - Improves developer experience

**Total Estimated Time:** 36-48 hours across all issues

---

## 📊 Impact Summary

| Issue | Impact | Effort | ROI |
|-------|--------|--------|-----|
| LICENSE | 🔴 Critical | 🟢 Low | ⭐⭐⭐⭐⭐ |
| Testing | 🔴 Critical | 🔴 High | ⭐⭐⭐⭐⭐ |
| CI/CD | 🔴 Critical | 🟡 Medium | ⭐⭐⭐⭐⭐ |
| Dependencies | 🔴 Critical | 🟡 Medium | ⭐⭐⭐⭐ |
| Docker | 🔴 Critical | 🟡 Medium | ⭐⭐⭐⭐ |

All five issues have **CRITICAL priority** and **HIGH ROI**. Addressing them will transform WalletWise into a production-ready, secure, and maintainable application.

---

**Ready to assign these issues? Copy them to GitHub Issues and start building! 🚀**

