### 🔄 Project Awareness & Context

- **Follow the existing TypeScript project structure** and maintain consistency with established patterns.

### 🧱 Code Structure & Modularity

- **Never create a file longer than 500 lines of code.** If a file approaches this limit, refactor by splitting it into modules or helper files.
- **Organize code into clearly separated modules**, grouped by feature or responsibility.
- **Use clear, consistent imports** (prefer relative imports within packages).
- **Use process.env** for environment variables.

### 🧪 Testing & Reliability

- **Always create Vitest unit tests for new features** (functions, classes, modules, etc).
- **Use TypeScript in tests** and maintain type safety throughout test suites.
- **After updating any logic**, check whether existing unit tests need to be updated. If so, do it.
- **Tests should be co-located** with source files using `.test.ts` naming convention.
  - Example: `src/core/data/fetch-accounts.ts` → `src/core/data/fetch-accounts.test.ts`
- **Use proper ESM module mocking** with `vi.mock()` for external dependencies.
- **Include comprehensive test coverage**:
  - 1 test for expected use (happy path)
  - 1 edge case (boundary conditions)
  - 1 failure case (error handling)
  - Mock external dependencies (actual-api.js, etc.)
- **Follow existing test patterns** in `src/core/` for consistency.

### 📎 Style & Conventions

- **Use TypeScript** as the primary language with strict type checking.
- **Follow ESLint and Prettier** configuration for consistent code formatting.
- **Use explicit type annotations** for function parameters and return types.
- **Prefer interfaces over types** for object shapes when possible.
- **Use JSDoc comments for complex functions** following TypeScript conventions:

  ```typescript
  /**
   * Brief summary of the function.
   *
   * @param param1 - Description of the parameter
   * @returns Description of the return value
   */
  function example(param1: string): Promise<Result> {
    // implementation
  }
  ```

- **Use `npm run build`** to compile TypeScript and **`npm run watch`** for development.
- **Follow Node.js/npm conventions** for package management and scripts.

### 📚 Documentation & Explainability

- **Update `README.md`** when new features are added, dependencies change, or setup steps are modified.
- **Comment non-obvious code** and ensure everything is understandable to a mid-level developer.
- When writing complex logic, **add an inline `# Reason:` comment** explaining the why, not just the what.

### 🧠 AI Behavior Rules

- **Never assume missing context. Ask questions if uncertain.**
- **Never hallucinate libraries or functions** – only use known, verified npm packages.
- **Check package.json dependencies** before using any external libraries.
- **Use Context7 for up-to-date library documentation** when working with external packages or APIs.
- **Maintain backward compatibility** when making changes to existing APIs or interfaces.
- **Always confirm file paths and module names** exist before referencing them in code or tests.
- **Never delete or overwrite existing code** unless explicitly instructed to or if part of a task from `TASK.md`.
