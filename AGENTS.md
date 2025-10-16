# AGENTS.md

## Commands
- Build: npm run build
- Lint: npm run lint
- Test: npm run test
- Test single: npm run test -- --testNamePattern="<test name>"
- Typecheck: npm run typecheck

## Code Style Guidelines
- Use ES6+ syntax for modern JavaScript features.
- Imports: Prefer ES6 imports over CommonJS require.
- Formatting: Use Prettier for consistent code formatting.
- Types: Use TypeScript for type safety where applicable.
- Naming: camelCase for variables/functions, PascalCase for classes/components.
- Error handling: Use try-catch blocks; throw descriptive Error objects.
- Comments: Add JSDoc for functions; avoid inline comments unless necessary.
- Linting: Follow ESLint rules; fix issues before committing.
- Testing: Write unit tests for functions; use Jest or similar framework.
- Security: Avoid logging secrets; validate inputs to prevent injection.