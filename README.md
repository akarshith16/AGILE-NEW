# Study Flow - Agile Planning

## Sprint 2: Foundation
*Enable students to upload their classes and schedule and have deadlines automatically organized, and SSO login/connection*

### AGILE-24: SSO Integration
**User Story:** As a student, I want to connect my university account (SSO), so that my data is securely imported automatically.

**Acceptance Criteria:**
- [ ] User can successfully log in using their university account (SSO)
- [ ] User session is maintained after login
- [ ] Login failure (invalid credentials) is handled with an error message
- [ ] User is redirected to the platform after successful login

### AGILE-19 & AGILE-18: Calendar View
**User Story:** As a student, I want to be able to view a calendar with all of my assignments and deadlines so that I can see all my deadlines and stay organized.

**Acceptance Criteria:**
- [ ] All assignments and deadlines are displayed in a calendar view
- [ ] Calendar shows correct dates and times for each item
- [ ] User can view tasks by day/week (basic navigation)
- [ ] Data displayed matches imported/synced data
- [ ] Interface is clear and easy to understand

### Data Sync & Import (Backend/Integration)
**Acceptance Criteria:**
- [ ] Courses and assignments are automatically imported from the university system
- [ ] Deadlines and exams are correctly associated with each course
- [ ] Data is stored and accessible within the platform
- [ ] Duplicate entries are not created during sync
- [ ] System reflects updates if new data is available (basic sync behavior)

### AGILE-17: Study Schedule Generation
**User Story:** As a student, I want to view a generated study schedule, so that I can avoid last-minute studying.

**Acceptance Criteria:**
- [ ] A study schedule is generated based on deadlines and availability
- [ ] Tasks are distributed across available time slots
- [ ] Schedule avoids conflicts with unavailable time
- [ ] User can view the generated schedule clearly
- [ ] Schedule updates when input data changes (basic level)

### AGILE-10: Availability Input
**User Story:** As a student, I want to input my availability, so that my schedule fits my lifestyle.

**Acceptance Criteria:**
- [ ] User can input available study times (e.g., time blocks)
- [ ] Availability data is saved correctly
- [ ] User can edit or update availability
- [ ] Availability is used in generating the study schedule
- [ ] Input interface is simple and easy to use
