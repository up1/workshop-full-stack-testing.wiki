# UI testing workshop
* [Playwright](https://playwright.dev/)
* Robot framework + Selenium Library

## Testing with Playwright

### 1. Install playwright with JavaScript
```
mkdir ui-test
cd ui-test
npm init -y
npm init playwright@latest
```

### 2. Edit file `playwright.config.js`
* Report
* VDO
* Web browser
```
reporter: [ ['html', { open: 'never' }], ['junit', { outputFile: './report/results.xml', open: 'never' }] ],

use: {
    trace: 'on-first-retry',
    video: 'on',
    testIdAttribute: 'data-testid',
},

projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
],
```

### 3. Run test
```
npx playwright test
```

Show report
```
npx playwright show-report
```

### 4. Run playwright in UI mode
```
npx playwright test --ui
```

### 5. Create new test case in folder `/tests/login.success.spec.js`

Simple test case
```
// @ts-check
const { test, expect } = require("@playwright/test");

test("Make it work", async ({ page }) => {
  await page.goto("http://localhost:3000/");

  // Expect a title "to contain" a substring.
  await expect(page).toHaveTitle("Home — Demo");

  // Go to sign in page.
  await page.click("text=Sign in");
  await expect(page).toHaveTitle("Login");

  // Check login form with email and password.
  await page.fill("input[name=email]", "demo@gmail.com");
  await page.fill("input[name=password]", "123456");

  // Submit the form from button Sign In
  await page.click("button:has-text('Sign In')");

  // Check menu have New blog and Settings
  await expect(page.locator("ul > li:nth-child(2) > a")).toHaveText("New Blog");
  await expect(page.locator("ul > li:nth-child(3) > a")).toHaveText("Settings");
  await expect(page.locator("ul > li:nth-child(4) > a")).toHaveText("Mockuser");
});
```

Improve test case with [test-step](https://playwright.dev/docs/api/class-test)
```
// @ts-check
const { test, expect } = require("@playwright/test");

test("Improve with test steps", async ({ page }) => {
  await page.goto("http://localhost:3000/");

  // Expect a title "to contain" a substring.
  await expect(page).toHaveTitle("Home — Demo");

  // Go to sign in page.
  await test.step("Go to sign in page", async () => {
    await page.click("text=Sign in");
    await expect(page).toHaveTitle("Login");
  });

  // Check login form with email and password.
  await test.step("Check login form with email and password", async () => {
    await page.fill("input[name=email]", "demo@gmail.com");
    await page.fill("input[name=password]", "123456");
    // Submit the form from button Sign In
    await page.click("button:has-text('Sign In')");
  });

  // Check menu have New blog and Settings
  await test.step("Check login form with email and password", async () => {
    await expect(page.locator("ul > li:nth-child(2) > a")).toHaveText(
      "New Blog"
    );
    await expect(page.locator("ul > li:nth-child(3) > a")).toHaveText(
      "Settings"
    );
    await expect(page.locator("ul > li:nth-child(4) > a")).toHaveText(
      "Mockuser"
    );
  });
});
```

### 6. Playwright [best practices](https://playwright.dev/docs/best-practices)
* [Test ID](https://playwright.dev/docs/locators#locate-by-test-id)

```
test("Improve with test id", async ({ page }) => {
  await page.goto("http://localhost:3000/");

  // Expect a title "to contain" a substring.
  await expect(page).toHaveTitle("Home — Demo");

  // Go to sign in page.
  await test.step("Go to sign in page", async () => {
    await page.click("text=Sign in");
    await expect(page).toHaveTitle("Login");
  });

  // Check login form with email and password.
  await test.step("Check login form with email and password", async () => {
    await page.getByTestId("email-input").fill("demo@gmail.com");
    await page.getByTestId("password-input").fill("123456");
    await page.getByTestId("submit-button").click();
  });

  // Check menu have New blog and Settings
  await test.step("Check login form with email and password", async () => {
    await expect(page.getByTestId("menu-list").locator("//li[2]/a")).toHaveText(
      "New Blog"
    );
    await expect(page.getByTestId("menu-list").locator("//li[3]/a")).toHaveText(
      "Settings"
    );
    await expect(page.getByTestId("menu-list").locator("//li[4]/a")).toHaveText(
      "Mockuser"
    );
  });
});
```

### 7. Playwright [best practices](https://playwright.dev/docs/best-practices)
* [Working with network](https://playwright.dev/docs/network)


Create new tests file in `/tests/blog.list.spec.js`
```
// @ts-check
const { test, expect } = require("@playwright/test");

test("Working with mock network", async ({ page }) => {
  // Mocking API
  await page.route(
    "**/api/blogs",
    async (route) => {
      const json = {
        blogCount: 2,
        body: [
          {
            id: 1,
            title: "Mock Blog from playwright test 01",
            description: "Description of blog 01",
            tags: ["tag 1", "tag 2"],
            username: "Somkiat Pui",
            createdDate: "2024/05/02",
            favoritesCount: 100,
          },
        ],
      };
      await route.fulfill({ json });
    }
  );

  await page.goto("http://localhost:3000/");
  await expect(page).toHaveTitle("Home — Demo");

  await page.click("text=Sign in");
  await expect(page).toHaveTitle("Login");

  await page.click("text=Home");
  await expect(page).toHaveTitle("Home — Demo");

  await expect(page.getByTestId("blog-list-item").locator("//a/h1")).toHaveText(
    "Mock Blog from playwright test 01"
  );
  await expect(page.getByTestId("blog-list-item").locator("//a/p")).toHaveText(
    "Description of blog 01"
  );
});
```

### Tips :: Generate test case with code-gen
```
npx playwright codegen localhost:3000
```

### 8. Visual testing or snapshot testing
* [Visual comparisons](https://playwright.dev/docs/test-snapshots)
* Run with [test tags](https://playwright.dev/docs/test-annotations#tag-tests)

File `home.screen.spec.js`
```
import { test, expect } from "@playwright/test";

test(
  "Check Home Screen",
  {
    tag: ["@visual"],
  },
  async ({ page }) => {
    await page.goto("http://localhost:3000/");
    await expect(page).toHaveTitle("Home — Demo");

    // Snapshot screen
    await expect(page).toHaveScreenshot();
  }
);
```

Run with tags `visual`
```
npx playwright test --grep @visual
```

Updating screenshots
```
npx playwright test --grep @visual --update-snapshots
```

### Step 9 :: Visual testing by locator/element
Write test case
```
test(
  "Check Popular Tags",
  {
    tag: ["@visual", "@popular-tags"],
  },
  async ({ page }) => {
    await page.goto("http://localhost:3000/");
    await expect(page).toHaveTitle("Home — Demo");
    await expect(
      page.getByTestId("popular-tags").locator("//div/p")
    ).toHaveText("Popular Tags");

    // Snapshot popular tags
    await expect(page.getByTestId("popular-tags")).toHaveScreenshot();
  }
);
```

Run with tags `popular-tags`
```
npx playwright test --grep @popular-tags

npx playwright test --grep @popular-tags --update-snapshots
```







