# Form Rules

- purpose - This document defines how forms are designed, structured, validated, and processed in LUNA.
## Forms must be:
simple
intuitive
mobile-friendly
fast to complete
safe for sensitive health data
## Forms are used for:
- user onboarding
- profile setup
- menstrual cycle logging
- period tracking
- symptom tracking
- mood tracking
- health notes
- settings management
- notification preferences
- privacy consent consistent across the entire application
## Form Design Principles
1. Simplicity
- Keep forms short
- Ask only what is necessary
- Avoid overwhelming users
2. Mobile-First
- Large tap targets
- Vertical layout
- Thumb-friendly design
3. Speed
- Quick entry 
# speed 
- Speed
- Quick entry methods
- Minimize typing
- Use smart defaults
- Allow skipping optional fields
4. Feedback
- Clear error messages
- Loading states
- Success confirmations
# Privacy
- no health data stored in local storage
- no logging of sensitive inputs in console
- no tracking of form inputs in analytics tools
- Only submission events may be tracked
 ## Accessibility
- All forms must be accessible to users with disabilities
no health data stored in local storage
- no logging of sensitive inputs in console
- no tracking of form inputs in analytics tools
- Only submission events may be tracked.
## Spacing
Use Tailwind spacing utilities for layout only.
## Number inputs
Used for:
age
cycle length
pain level
Constraints must exist.
Cycle length:
- minimum: 21
- maximum: 45
### Date picker 
period start date
period end date
cycle logging
## Toggle Inputs
opt-in settings
- notifications
- consent permissions
# Error Display
Errors must appear inline near the field.
## pill selector 
Used for:

symptoms
moods
flow levels
## Submission Handling 
- All forms must use the same submission handling pattern
User completes form
- Client validation runs
- Submit to API route
- Server validation runs
- Data saved to database
- UI updates
## Success feedback displayed
- toast notification
- UI state update
- calendar refresh
## Data Integrity Rules 
- No health data stored in local storage
- Forms must respect database constraints.
## Error Recovery
network failure
- server error
- validation failure
- User data must not be lost.
## Security Rules
- CSRF protection
- rate limiting
- server validation
- no logging of form values
- HTTPS only

