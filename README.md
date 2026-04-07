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

When tests fail, developers need to find the buggy code quickly. **Fault Localization (FL)** identifies suspicious lines. **Spectrum-Based Fault Localization (SBFL)** is a common way to do this where code lines are ranked based on suspiciousness scores derived from passing/failing test coverage. [Flacoco](https://github.com/ASSERT-KTH/flacoco) is an example of an SBFL tool ([paper link](https://openreview.net/forum?id=7rXjlQtFYg)). SBFL tools like Flacoco works in three steps:

1. **Execute all tests** and record which ones pass/fail
2. **Track code coverage** for each test (which lines each test executes)
3. **Compute suspiciousness scores** using a formula for example:
   - Lines executed by many failing tests -> HIGH suspiciousness
   - Lines executed by many passing tests -> LOW suspiciousness
   - Lines not executed by any test -> Not ranked

Developers inspect lines from highest to lowest suspiciousness until they find the bug. Flacoco uses the **Ochiai formula** (you can read about it [here](https://ieeexplore.ieee.org/abstract/document/4041886)).

In this exercise, you will use Flacoco for FL in two stages:

1. **Demo Repository (Part 1):** a small demo repository where bug localization is straightforward.
2. **Real-World Defect4J bug (Part 2):** a real Defects4J bug from Apache Commons Lang where debugging is more complex.

---

## Repositories and Datasets for Investigation

This exercise uses two different codebases:

- **Part 1 demo repository:**
  - `main`: all tests pass
  - `bug-1`: Calculator bug
  - `bug-1-fixed`: Calculator fixed version
  - `bug-2`: Bank bug
  - `bug-2-fixed`: Bank fixed version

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

### Part 1: Controlled Fault Localization (25 minutes)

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

#### Step 1.5: Investigate the Demo Bug (`bug-2`) **Optional**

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

### Part 2: Real-World Fault Localization with Defects4J (40 minutes)

**Goal:** Apply the same FL workflow to a production bug in Apache Commons Lang.

#### Step 2.1: Install Defects4J

```bash
cd ..
git clone https://github.com/rjust/defects4j.git
cd defects4j
./init.sh
export PATH=$PATH:"$(pwd)"/framework/bin
defects4j info -p Lang
```

#### Step 2.2: Checkout the Buggy Version (Lang-33b)

```bash
cd ..
defects4j checkout -p Lang -v 33b -w lang-33-buggy
cd lang-33-buggy
```

Build and run tests:

```bash
defects4j compile
defects4j test
```

You should see **1 failing test**.

- **Screenshot 3:** failing test output
- Record: failing test name and error message

#### Step 2.3: Run Flacoco

```bash
# If you opened a new terminal, set JAR_PATH again:
# export JAR_PATH="$(ls ../flacoco/target/*-jar-with-dependencies.jar)"

java -jar "$JAR_PATH" \
  --projectpath . \
  --classpath target/classes \
  --binTestDir target/test-classes
```

- **Screenshot 4:** top suspicious lines

#### Step 2.4: Investigate Ranked Lines

Use Flacoco ranking to inspect likely bug locations.

Helpful command:

```bash
find . -name "ArrayUtils.java" -path "*/src/*"
```

For your report, include:

- The failing test name and what behavior it expects
- The top suspicious line(s) from Flacoco and why they are plausible
- How you used the failing test + suspicious lines together to locate the faulty line
- The actual faulty line and its rank (top 5/top 10..)

#### Step 2.5: Verify with Fixed Version

```bash
cd ..
defects4j checkout -p Lang -v 33f -w lang-33-fixed
diff lang-33-buggy/src/main/java/org/apache/commons/lang3/ClassUtils.java \
     lang-33-fixed/src/main/java/org/apache/commons/lang3/ClassUtils.java
```

- **Screenshot 5:** diff showing the fix

Record what changed and whether FL helped narrow your search effectively.

---

## Submission Instructions

Submit the following to **Brightspace**:

### Required Submissions

**Total Points: 35 points**

1. **Part 1 (10 points)**
   - Correct bug explanation
   - Suspiciousness score and rank
   - Include required documentations
   - Include required screenshots

2. **Part 2 (25 points)**
   - Correct bug explanation
   - Suspiciousness score and rank
   - Include required documentations
   - Include required screenshots

### Submission Format

- Submit one combined PDF containing:
  - screenshots
  - analysis and reflections
  - comparison table
- File naming suggestion: `LastName_FirstName_SA_Topic3Handson.pdf`
- Include brief **GenAI Disclosure** if applicable

---

## Resources

- [Flacoco GitHub](https://github.com/ASSERT-KTH/flacoco)
- [Flacoco Wiki](https://github.com/ASSERT-KTH/flacoco/wiki)
- [Defects4J GitHub](https://github.com/rjust/defects4j)
- [FLACOCO paper](https://openreview.net/forum?id=7rXjlQtFYg)

---

## Acknowledgements

This exercise was developed with assistance from [Claude](https://claude.ai/)and [Cursor](https://cursor.com/). These tools were used to:

- Brainstorm ideas for the exercise structure and tasks
- Draft and refine this README documentation

---

## License

MIT License - See [LICENSE](LICENSE) file for details.
