# In-Class Exercise: Defect Detection and Repair

## Technical Requirements

Before starting this exercise, ensure you have the following:

### Software

- **Java 11+** - verify with `java -version`
- **Maven** - verify with `mvn -version`
- **Git**

### Skills

- Basic Java project structure understanding
- Basic Git branching and checkout operations
- Ability to interpret unit test failures

### Setup Verification

Run these commands to verify your setup:

```bash
java -version   # Should show Java 11 or higher
mvn -version    # Should show Maven is installed
git --version   # Should show Git is installed
```

---

## Overview

When tests fail, developers need to find the buggy code quickly. **Fault Localization (FL)** helps by ranking code lines based on suspiciousness scores derived from passing/failing test coverage. [Flacoco](https://github.com/ASSERT-KTH/flacoco) is a **Spectrum-Based Fault Localization (SBFL)** tool ([paper link](https://openreview.net/forum?id=7rXjlQtFYg)). SBFL tools like Flacoco works in three steps:

1. **Execute all tests** and record which ones pass/fail
2. **Track code coverage** for each test (which lines each test executes)
3. **Compute suspiciousness scores** using a formula for example:
   - Lines executed by many failing tests → HIGH suspiciousness
   - Lines executed by many passing tests → LOW suspiciousness
   - Lines not executed by any test → Not ranked

Developers inspect lines from highest to lowest suspiciousness until they find the bug. Flacoco uses the **Ochiai formula** (you can read about it [here](https://ieeexplore.ieee.org/abstract/document/4041886)).

In this exercise, you will use Flacoco for FL in two stages:

1. **Demo Repository (Part 1):** a small demo repository where bug localization is straightforward.
2. **Real-World Defect4J bug (Part 2):** a real Defects4J bug from Apache Commons Lang where debugging is more complex.

---

## Repositories and Datasets for Investigation

This exercise uses two different codebases:

- **Part 1 demo repository:**
  - `main`: all tests pass
  - `bug-1`: Calculator bug (simple)
  - `bug-1-fixed`: fixed version

- **Part 2 real bug dataset:** **Defects4J** with Apache Commons Lang
  - Project: `Lang`
  - Bug ID: `33b` (buggy) and `33f` (fixed)

---

## GenAI Usage Policy

The use of Generative AI tools (e.g., ChatGPT, Cursor, GitHub Copilot, Claude) is permitted for this exercise with the following guidelines:

### Allowed Uses

- Understanding Flacoco options and output format
- Understanding Defects4J commands and setup errors
- Debugging environment/tooling issues
- Clarifying concepts (SBFL, suspiciousness, coverage-based ranking)

### Not Allowed

- Having AI generate your full report answers
- Submitting analysis you cannot explain yourself

### Requirements

- You must be able to explain all steps and conclusions in your own words
- Include a brief disclosure of AI support used in your submission (if any)

---

## Exercise Instructions

**Total Time: 75 minutes**

---

### Set Up Your Repository (5 minutes)

**Create your own repository from this template:**

1. Click **"Use this template"** button (green button at the top of the repo)
2. Select **"Create a new repository"**
3. Name it appropriately (e.g., `SAhandons-topic4-yourname`)

**Clone your repository:**

```bash
git clone <your-repo-url>
cd <repo-name>
```

> **Note:** Do NOT fork or clone this template directly. Always use the "Use this template" button to create your own copy.

---

Quickly inspect:

- `src/main/java/calculator/Calculator.java`
- `src/test/java/calculator/CalculatorTest.java`
- `pom.xml`

---

### Part 1: Controlled Fault Localization (30 minutes)

**Goal:** Learn the FL workflow on a small, intentionally buggy codebase.

#### Step 1.1: Checkout Buggy Branch and Run Tests

```bash
git checkout bug-1
mvn clean compile test-compile
mvn test
```

You should see **2 failing tests**.

- **Screenshot 1:** test output with failures
- Record: which operation seems broken based on test names/errors

#### Step 1.2: Clone and Build Flacoco

```bash
cd ..
git clone https://github.com/ASSERT-KTH/flacoco.git
cd flacoco
mvn clean package -DskipTests
```

After the build completes, set the jar path in a variable:

```bash
export JAR_PATH="$(ls "$(pwd)"/target/*-jar-with-dependencies.jar)"
echo "$JAR_PATH"
```

#### Step 1.3: Run Flacoco on Part 1 Project

```bash
cd flacoco-lab-demo
java -jar "$JAR_PATH" \
  --projectpath . \
  --classpath target/classes \
  --testclasspath target/test-classes
```

Review suspiciousness output (top-ranked lines first).

- **Screenshot 2:** top suspicious lines from Flacoco output

#### Step 1.4: Investigate and Validate

Inspect `Calculator.java` beginning from the highest-ranked line.

For your report, document:

- Suspiciousness score of the actual buggy line
- Bug rank (top 1/top 3/etc.)
- Short bug explanation

Compare against fixed branch:

```bash
git checkout bug-1-fixed
```

Record what changed in the fix.

---

#### Step 1.5: Investigate the Demo Bug (`bug-2`)

Now apply the same workflow to a less obvious bug in the same demo repository.

```bash
git checkout bug-2
mvn clean compile test-compile
mvn test
```

Record:

- How many tests fail?
- Which failing test(s) point to the problematic behavior?

Run Flacoco again:

```bash
java -jar "$JAR_PATH" \
  --projectpath . \
  --classpath target/classes \
  --binTestDir target/test-classes
```

- **Screenshot 3:** Flacoco ranking for `bug-2` (top 15 lines)

For your report, analyze:

- Where does the actual bug rank (Top 5? Top 10?)
- Is it easier or harder than `bug-1` to localize?
- Did non-buggy lines rank above the actual bug?

Verify with fixed version:

```bash
git diff bug-2 bug-2-fixed src/main/java/bank/BankAccount.java
```

---
