# Coding Standards

This page outlines the coding standards for GoodFood website. Our team has collectively agreed on these standards to keep the codebase consistent and maintainable.

Although the original project specification outlined Kotlin, our group collectively agreed to use Node.js after a discussion with our product owner. To maintain consistency with the specification, we adapted our coding conventions to align with Kotlin's standard where possible. In the following sections below, they outline the implementations of the set standards. However, some exceptions were made due to the syntax differences between Kotlin and JavaScript (JS). These exceptions are highlighted in their respective section.

## Tools
[ESLint](https://eslint.org/) was integrated into our workflow. ESLint was chosen as it was easily implementable into most text editors and can be run in our CI/CD pipeline, since some of the members were using various text editors. 

The ESLint custom rules was set up to flag most of the issues as **warnings** (`warn`), rather than errors to allow the team to focus on development. The custom rules mirrors Kotlin's formatting conventions directly into our code as Kotlin's formatter is not available in JS.

During the ESLint setup, the automatic linting fix was enabled. This meant when linting was ran in the terminal, the warnings would automatically be fixed so the team could focus on feature development.

### Installation Process

1. Go to your terminal and type the following command: `npm install lint`
2. Once all the modules and dependencies are installed, the following command can be used to run ESLint: `npm run lint`

## Code Style and Formatting

### Indentation

Indentation uses **four** spaces to match Kotlin standard.

`"indent": ["warn", 4]`

In the JS ecosystem, **two** spaces is more common than four.

### Quotes

**Double quotations** for strings to match Kotlin standard.

`"quotes": ["warn","double",{"avoidEscape": true}]`

In JS ecosystem, **both** types are supported.

### Trailing spaces

**Trailing spaces** (blank spaces after commands) was set to match Kotlin standard.

`"no-trailing-spaces": "warn"`

### End of Files

**One empty line** at the end of files was set to match Kotlin standard.

`"eol-last": ["warn","always"]`

### Blank/empty lines

**Maximum of one blank line** was set to match Kotlin standard.

`"no-multiple-empty-lines": ["warn",{"max":1}]`

### Spacing around operators

**Spacing around operators**, such as + and -, was set to match Kotlin standard.

`"space-infix-ops": "warn"`

### Spacing around keywords

**Spacing around keywords**, such as if and else, was set to match Kotlin standard.

`"keyword-spacing": ["warn",{"before": true,"after":true}]`

This was done on both before and after the keyword.

### Spacing around brackets/braces

**Spacing around brackets/braces**, such as {...} and (...), was set to match Kotlin standard.

`"space-before-blocks": "warn"`

## Coding Quality

### Unused variables

Any **unused variables** are flagged by the linter to match Kotlin standard.

`"no-console": "warn"`

### Explicit declaration names

Encourages **explicit declarations** set to match Kotlin standards.

`"no-undef": "warn"`

### Lexical declarations

This one exception was made when checking for linting. As this does not affect code logic or correctness, this rule was turned off as ESLint automatically flagged this. 

`"no-case-declarations": "off"`

## Naming Conventions

Most naming conventions were _not strictly enforced_, but we tried to follow the rules where possible. These exceptions were mainly seen when retrieving data.

- Most variables and functions used **camelCase**. 
  - Example: `validateListDisplay`
- Constants used **all uppercase**. Constants are seen mainly in the _test files_.
  - Example: `TEST_USERID`
- Classes used **PascalCase**.
  - Example: `GoalsError`

As a group, we ensured that any naming conventions used in the code were descriptive. This was for readability purposes so that when the other person reads the code, it would make sense. 

## Comments

- Comments left in the code should be used to briefly explain the functionality of a certain implementation when it is not clear by just looking at it. 
- Rather than having lengthy comments for every function, we ensured the naming convention was appropriate. Since every function performs a specific action within the code, the naming was based on that rather than a random one. 

## Git and Testing

- When a new feature is implemented in the production code, they require unit tests.
- Tests are stored in a dedicated section: `backend/testing/`
  - In this file, they are broken down further into testing individual modules. For a more detailed breakdown, refer to the dedicated testing section.
- Our team integrated both types of branches: feature and developer branches. This was not strictly enforced as we peer-reviewed the code on own local branches then push to a specified remote feature branch.

## Debugging

In Kotlin, `println` is used rather than `console.log`. `console.log` is JS-specific meaning there is no Kotlin equivalent. KLint does flag `println`, but not by default whereas JS lint flags this by default. To prevent debugging comments being left in production code, the rule was enforced via ESLint as a warning.

`"no-console": "warn"`

