**User Story:** As a user, I want the map to display recycling station icons in green, yellow, or red based on capacity, along with a specific icon if the station is littered, so that I can instantly see the status of nearby stations.

**Task:**
The development team will need to design or acquire SVG map pins representing the different capacity states along with a distinct litter badge. Following this, frontend logic must be implemented to seamlessly map backend capacity metrics to these visual states, including conditional rendering for the litter overlay. Finally, a visual legend must be added to the map interface to clearly explain these icons and colors to the users.

**Acceptance Criteria:**
* Map pins dynamically render as Green (Low), Yellow (Medium), or Red (Full) based on the latest aggregated capacity data.
* A distinct "littered" badge or overlay appears on the map pin if the station has recent litter reports.
* Status colors and icons update seamlessly when new data is pulled, without requiring a full page refresh.
* Information to explain the colors and icons should be available to the user.




