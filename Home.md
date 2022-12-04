# Basics
## Installation 
`npm playwright install@latest`

## Run tests 
### Running all tests
`npx playwright test`

### Running a single test file
`npx playwright test landing-page.spec.ts`

### Run a set of test files
`npx playwright test tests/todo-page/ tests/landing-page/`

### Run files that have landing or login in the file name
`npx playwright test landing login`

### Run the test with the title
`npx playwright test -g "add a todo item"`

### Running tests in headed mode
`npx playwright test landing-page.spec.ts --headed`

### Running tests on a specific project
`npx playwright test landing-page.ts --project=chromium`




## Generate HTML Test Report 
`npx playwright show-report`

> TIP: Add `// @ts-check` at the start of each test file when using JavaScript in VS Code to get automatic type checking.

# Assertions

## Soft Assertions
Failed soft assertions do not terminate test execution, but mark the test as failed.

`// Make a few checks that will not stop the test when failed...`

`await expect.soft(page.locator('#status')).toHaveText('Success');`

`await expect.soft(page.locator('#eta')).toHaveText('1 day');`

> **NOTE**: At any point during test execution, you can check whether there were any soft assertion failures:

> `// Avoid running further if there were soft assertion failures.`

> `expect(test.info().errors).toHaveLength(0);`
