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
