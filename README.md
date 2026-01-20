# ESLint Configuration in a Node.js Project

## Steps I followed
1. Created a new Node.js project using `npm init`.
2. Installed and configured ESLint using `npm init @eslint/config`.
3. Examined the generated ESLint configuration file.
4. Modified ESLint rules for:
   - `semi` (semicolon usage)
   - `quotes` (quotation marks)
5. Created `yourfile.js` and ran ESLint using `npx eslint yourfile.js`.

## Issues encountered and how I resolved them
- ESLint was initially configured for a browser and React environment.
- I resolved this by updating the ESLint configuration to use a Node.js environment and removing React-related settings.
- I also learned that ESLint shows no output when there are no errors, which is expected behavior.

## Observations
ESLint helps maintain code quality by enforcing consistent coding styles and identifying potential bugs early. It is especially helpful in larger projects where consistent formatting and error checking are important.

## ESLint Output Screenshot
![ESLint output](./eslint-output.png)
