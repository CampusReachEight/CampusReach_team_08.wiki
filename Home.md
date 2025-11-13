# 📖 CampusReach Wiki

## 1. How to Build

Here’s a cleaner, properly formatted version of your instructions with consistent structure and indentation:

---

### Running the App

#### 1. From the Emulator in Android Studio

**Requirements:**

* Android Studio (latest version)
* JDK 11 or higher
* Android SDK (API 24 or higher)

**Setup:**

1. Clone the repository and open it in Android Studio.
2. Configure Firebase by adding `google-services.json` [Full tutorial available here](https://github.com/swent-epfl/public/blob/main/bootcamp/deliverables/B1/1-EnvironmentSetup.md)
3. Set up your Google Maps API key in `local.properties` (optional) as MAPS_API_KEY=AIza...

**Run:**

* Start `MainActivity` and the app will launch in the emulator.

#### 2. From an Android Mobile Device

1. Download the APK from the [latest build's artifacts](https://github.com/CampusReachEight/CampusReach_team_08/actions/workflows/build.yml).
2. Install the APK on your mobile device.
3. Run the app.
4. If the login doesn't work, download the APK [#92](https://github.com/CampusReachEight/CampusReach_team_08/actions/workflows/build.yml).

---

## 2. Contribution Process

### Code & Branching

* **Branch names:**

  * `feature/<short-name>`: For added features and related tests.  
  * `bugfix/<issue-number>`: For regular bug fixes.  
  * `hotfix/<short-name>`: For last-minute urgent PRs that need to be merged quickly (e.g., critical bug or production issue). These should be used sparingly and typically bypass normal sprint scheduling.  

* **Pull Requests (PRs):**

  * A mockup/template PR can be viewed in the following page: [PR Templtate](https://github.com/CampusReachEight/CampusReach_team_08/wiki/PR-Template)
  * Must be reviewed by at least **one teammate** before merging.  
  * Review must cover **both design and implementation**.
  * **Code comment guidelines:**
    * Comments templates available in page [Code comments templates](https://github.com/CampusReachEight/CampusReach_team_08/wiki/Code-comments-templates)
    * Use clear, concise comments to explain non-obvious logic.  
    * Avoid commenting the author; focus on the code.  
    * Ask clarifying questions when needed; provide constructive suggestions for improvements.  
    * Try to leave positive and constructive feedback when appropriate.  
  * **PR GitHub comment guidelines:**

    * Include a brief summary of changes.  
    * Attach screenshots if the PR affects the UI.  
    * Explain the purpose and impact of the change clearly.

* **Code Review Best Practices:**

  * Read the **entire code** before commenting.  
  * Discuss potential **integration issues** when reviewing new features.  
  * Verify proper use of **design patterns** and adherence to project conventions.  
  * Ensure commit messages + code together clearly explain the changes.  
  * All reviews must be conducted in **English**.  
  * For trivial changes (e.g., minor typo fixes), a simple `LGTM` (Looks good to me :) ) is sufficient.  

* **Merges:**

  * Use **Squash & Merge** into `main` for all PRs.  

* **Conflict Resolution:**

  * Address conflicts **before merging**.  
  * Discuss via GitHub Issues or team channels (Discord/Telegram) if resolution is unclear.  

* **Tagging Convention:**

  * Tags mark milestone-ready versions of the project.  
  * Format: `M<number>` → corresponds to project milestones.  

---

### Roles & Meetings

* **Stand-ups:**  
  * Wednesdays: PR review discussion time + Sprint review prep meeting  
  * Saturdays/Mondays (TBD): Weekly sprint briefing  
* **Sprint reviews:**  
  * Fridays:  
    * Part 1: Current week's tasks results review with currently assigned PO and SM roleplayers (details below)  
    * Part 2: Next week's tasks reassignment with the next week's PO and SM roleplayers  
* **Sprint roles:** PO (Product Owner) and SM (Scrum Master) rotation every week; details on [Google Docs](https://docs.google.com/document/d/1k5nHAGp_OLZTIBUYMbwtb8qOAZo_F6yIICyrNDmxdKM/edit?tab=t.0#heading=h.anrlcrsvwm3p)  

---

## 3. Features Overview

| Milestone   | Due date  | Description                                                                              |
|:------------|:---------:|:-----------------------------------------------------------------------------------------|
| M1          | 17/10     | Functional login, overview, and profile setup interfaces + Firebase backend integration  |
| M2          | TBD       | TBD                                                                                     |
| M3          | TBD       | TBD                                                                                     |

---

## 4. Design
* **Figma:** [CampusReach Design](https://www.figma.com/files/team/1547656276928544643/project/462600673/CampusReachTeam8?fuid=1547656274394050997)  
* UI built with **Jetpack Compose**.  
* Principle: minimal, accessible, student-friendly.

### 5. Architecture
[**Architecture diagram figma available here**](https://www.figma.com/design/yc3KeqSlTPlHXqwDUrHBgG/CampusReach?node-id=327-449)


<img width="1400" height="1000" alt="ArchitectureDiagram" src="https://github.com/user-attachments/assets/24898705-2437-45e2-ab05-3cc35513709e" />

---

## 6. CI/CD & Testing

* **GitHub CI:** See [`CI.yml`](./.github/workflows/CI.yml) for full configuration.  
* **SonarCloud workflow:** Overview available [here](https://sonarcloud.io/project/overview?id=CampusReachEight_CampusReach_team_08)  

* **Triggers:**

  * PRs → run build, unit tests, end-to-end tests, JaCoCo coverage, and SonarCloud scan.  
  * `main` branch → same checks; optionally produces APK artifacts.  
  * `feature/*` branches → same as main; serves as immediate bug report tool  

* **Tests & Coverage:**

  * **Unit Tests:** Executed automatically; coverage report via JaCoCo.  
  * **End-to-End Tests:** Runs on emulator using Firebase; tutorial available [here](https://github.com/swent-epfl/public/blob/main/bootcamp/deliverables/B2/1-SetupBackend.md); ensures critical flows work.  
  * **Quality Gates:** SonarCloud enforces code quality, coverage, and bug detection.  

* **Developer Guidelines:**

  * PRs should pass all checks before merge.  
  * CI failures often relate to tests, linting, or environment misconfiguration—consult CI logs for details.  

* **Optional:** Add CI status badges to the README to track build, coverage, and Sonar quality gate.  

---

## 7. Additional Resources

- [Course README](https://github.com/swent-epfl/public/blob/main/project/README.md): Project and workload expectations