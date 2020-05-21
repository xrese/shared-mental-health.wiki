This document contains the current Feature List, the revised set of User Stories, and the key Use Cases developed from initial Requirements Gathering.

## Feature List

A Simple Bulleted list of the features requested by our Stakeholders. This list is divided into two sublists: MVP and Beyond MVP.

### MVP

### Beyond MVP

## User Stories

Each feature in the feature list is revised into a User Story. These stories have the following template:

```
As a [who wants to accomplish something]
I want to [what they want to accomplish]
So that (why they want to accomplish that thing)

Acceptance Criteria: (conditions that the product must meet to be accepted by the who)
Scenario: (name of scenario)
- Given (some precondition which identifies the starting state)
- When (I do some action - be specific)
- Then (I expect some result - the outcome of the when)
- And (used to continue any of the previous statements)
```

1. **Story:** As a patient I want to be provided information on causes of XX so that I can understand what they are and how they affect me.

   **Acceptance Criteria:**
   - **Scenario:** Show cause info popup
   - **Given:** A listing of causes
   - **When:** The user selects one (by tapping on its name/picture)
   - **Then:** A popup displaying a description of that cause is shown
   - **And:** The rest of the app is darkened to allow focus to be on the popup

2. **Story:** As a patient I want to be provided information on the symptoms of XX so that I can understand what they are and how they may affect me.

   **Acceptance Criteria:**
   - **Scenario:** Show symptom info popup
   - **Given:** A listing of symptoms
   - **When:** The user selects one (by tapping on its name/picture)
   - **Then:** A popup displaying a description of that symptom is shown
   - **And:** The rest of the app is darkened to allow focus to be on the popup

3. **Story:** As a patient I want to be warmly welcomed to the app so that I feel I can use this app to discover more about XX and discuss openly

   **Acceptance Criteria:**
   - **Scenario:** The Welcoming Screen
   - **Given:** User starts the app
   - **Then:** A welcome screen displaying a warm background is shown
   - **And:** A description of the purpose of the app is provided
   - **And:** A next button is shown to allow them to move to information gathering

4. **Story:** As a patient I want to be able to exit back to the welcome screen at any time so that I do not feel too much pressure on making any decision

   **Acceptance Criteria:**
   - **Scenario:** Exit to Welcome at ANY time
   - **Given:** User is on any screen (excluding a popup) of the app
   - **When:** User presses the Exit button (floating action button)
   - **Then:** The welcome screen is presented
   - **And:** They must restart the process
   - **But:** They may by-pass the understanding section


## Use Cases

Use case descriptions will be provided to further describe the requirements, of key features, which could not be captured by a user story. Each Use Case description will use the following template:

```
Name:
Short Description
Pre-conditions:
Post-conditions:
Error-conditions:
Error State:
Trigger:
Actor(s):
Sequence:
 1.
 2.
 n.
Alternatives:
Optional:
```
