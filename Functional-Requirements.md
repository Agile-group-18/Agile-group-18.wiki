### Requirement
The system shall provide an interactive map interface that displays the real-time status of local recycling stations and allows users to submit their own status observations.

#### **1. Visual Capacity and Litter Indicators** 🔗 **Issue:** `#ISSUE-ID`

**User Story:** As a user, I want the map to display recycling station icons in green, yellow, or red based on capacity, along with a specific icon if the station is littered, so that I can instantly see the status of nearby stations.

**Task:**
The development team will need to design or acquire SVG map pins representing the different capacity states along with a distinct litter badge. Following this, frontend logic must be implemented to seamlessly map backend capacity metrics to these visual states, including conditional rendering for the litter overlay. Finally, a visual legend must be added to the map interface to clearly explain these icons and colors to the users.

**Acceptance Criteria:**
* Map pins dynamically render as Green (Low), Yellow (Medium), or Red (Full) based on the latest aggregated capacity data.
* A distinct "littered" badge or overlay appears on the map pin if the station has recent litter reports.
* Status colors and icons update seamlessly when new data is pulled, without requiring a full page refresh.
* Information to explain the colors and icons should be available to the user.

#### **2. Submit Station Status Reports** 🔗 **Issue:** `#ISSUE-ID`

**User Story:** As a user, I want to submit a report detailing the current fullness and litter status, so that I can help keep the map accurate for other users in my community.

**Task:**
Create a straightforward user interface that allows community members to easily submit their status observations. The system must reliably capture, validate, and store these submissions, automatically linking each report to the correct location and time. Finally, the process needs to provide immediate, clear feedback to let users know their report was successfully received.

**Acceptance Criteria:**
* A "Submit Report" button is easily accessible when a user clicks on a specific recycling station on the map.
* The reporting form allows the user to select fullness and toggle a "Littered" status.
* The system records the submission with a timestamp and associates it with the correct station ID.
* The user receives a clear success message upon successful submission.

#### **3. View Community Status Reports** 🔗 **Issue:** `#ISSUE-ID`

**User Story:** As a user, I want to see recycling stations' current status reports submitted by others, so that I know exactly what to expect when planning my waste disposal.

**Task:**
design an intuitive view that allows users to easily read the latest community reports when selecting a location. The system must organize these updates chronologically from newest to oldest, display how long ago each was submitted in plain language, and provide an encouraging prompt inviting users to contribute if a location currently has no prior reports.

* Clicking on a map pin opens a detail view that includes a "Recent Reports" section.
* The list displays reports sorted by the most recent submission first.
* Each entry shows the reported capacity, litter status, and a relative timestamp (e.g., "Reported 2 hours ago").
* If no reports exist, the UI displays a friendly empty state (e.g., "Be the first to report the status of this station!").




