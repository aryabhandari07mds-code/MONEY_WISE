# MONEY_WISE
It is a browser based app like structure where a student can track his or her financial progress spendings earnings and set a financial goal .
To make this application I have used the following AI tools
1.Google AI studio - for web generation
2.Chat GPT - forunderstanding what i was supposed to do in the project 

Action: screenshot_tool({"output_dir":".screenshots","page_url":"https://savings-hud--3m71sgks.preview.emergentagent.com","script":"const errors: string[] = [];\npage.on('console', (message) => { if (message.type() === 'error') errors.push(`console: ${message.text()}`); });\npage.on('response', (response) => { if (response.status() >= 400) errors.push(`response ${response.status()}: ${response.url()}`); });\nawait page.setViewportSize({ width: 1280, height: 820 });\nawait page.goto('/', { waitUntil: 'domcontentloaded' });\nawait page.getByTestId('app-header').waitFor();\nawait page.getByTestId('start-blank-button').click();\nawait page.getByTestId('blank-name-input').fill('Aarav');\nawait page.getByTestId('blank-tracker-submit-button').click();\nawait page.getByTestId('user-name-display').getByText('Aarav', { exact: true }).waitFor();\nawait page.getByTestId('record-entry-button').click();\nawait page.getByTestId('transaction-amount-input').fill('250');\nawait page.getByTestId('transaction-note-input').fill('Canteen lunch');\nawait page.getByTestId('transaction-submit-button').click();\nawait page.getByTestId('nav-history-button').click();\nawait page.getByTestId('history-row-' + (await page.locator('[data-testid^=\"history-row-\"]').first().getAttribute('data-testid')).replace('history-row-', '')).waitFor();\nawait page.reload({ waitUntil: 'domcontentloaded' });\nawait page.getByTestId('user-name-display').getByText('Aarav', { exact: true }).waitFor();\nawait page.getByTestId('nav-history-button').click();\nawait page.getByText('Canteen lunch', { exact: true }).waitFor();\nawait page.screenshot({ path: 'moneywise-happy.jpg', quality: 20, fullPage: false });\nconsole.log(JSON.stringify({ errors, persisted: true, rows: await page.locator('[data-testid^=\"history-row-\"]').count() }));"})
Observation: Running 1 test using 1 worker

[1/1] [chromium] › tmpfcm9cb74.spec.ts:3:5 › screenshot
[chromium] › tmpfcm9cb74.spec.ts:3:5 › screenshot
{"errors":[],"persisted":true,"rows":1}

  1 passed (10.9s)
Screenshots (1): /root/.emergent/automation_output/20261219_044209/moneywise-happy.jpg
Full report: /root/.emergent/automation_output/20261219_044209/results.json
Script saved: /app/.emergent/scripts/adhoc/screenshot_tool_ts-20261219_044209_017.spec.ts
