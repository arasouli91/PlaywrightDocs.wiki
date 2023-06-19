Use **Codegen** and the **Playwright Inspector** to record and generate automated test code. We'll use an example of a user navigating through a UI, performing actions, and then **generating the corresponding test code**.

Step 1: Create a Test File:

1. Create a new file called `example.test.ts`.
2. Import the necessary modules by adding the following lines at the beginning of the file:
   ```typescript
   import { test, expect } from "@playwright/test";
   ```

Step 2: Define the Test:

1. Add a new test block using the `test` function:
   ```typescript
   test("Recorded Test", async ({ page }) => {
     // Test code goes here
   });
   ```

Step 3: Add Steps and Record in Playwright Inspector:

1. Inside the test block, add the necessary steps by interacting with the application.
   ```typescript
   test("Recorded Test", async ({ page }) => {
     // Navigate to the starting URL
     await page.goto("https://example.com");

     // Perform actions on the page
     await page.click("button#submit");
     await page.fill("input#username", "testuser");
     await page.fill("input#password", "secretpassword");

     // Pause the test to open the Playwright Inspector
     await page.pause();
   });
   ```

Step 4: Run the Test and Use Playwright Inspector:

1. Open a terminal and navigate to your project directory.
2. Execute the test by running `npx folio`.
3. When the test reaches the `await page.pause()` statement, it will pause the execution.
4. In the terminal, you will see a message similar to `BrowserContexts: press "i" to launch the Playwright Inspector`.
5. Press the "i" key to launch the Playwright Inspector. This will open a new browser window with the test page and the Inspector UI.

Step 5: Perform Actions in Playwright Inspector:

1. In the Playwright Inspector, interact with the page as needed to perform actions such as clicking buttons, filling forms, etc.
2. As you perform actions, the Playwright Inspector will capture those actions.

Step 6: Generate Test Code:

1. After performing the desired actions in the Playwright Inspector, switch back to the terminal.
2. Press "Ctrl+C" to stop the test execution.
3. In the terminal, you will see a message indicating that the test run has finished, and it will include a command to generate code based on the recorded actions. It will look like:
   ```bash
   Run "npx playwright codegen" to generate test code.
   ```
4. Run the suggested command in the terminal: `npx playwright codegen`.
5. The codegen command will generate the corresponding test code based on the recorded actions in the Playwright Inspector.

Step 7: View the Generated Test Code:

1. After running the codegen command, you will see the generated test code in the terminal.
2. The generated code will include the necessary imports, the test structure, and the recorded actions translated into Playwright test code.