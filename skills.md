# General skills rules
This file defines baseline engineering, health safety, and product standards applied across the LUNA repository.
## Code organization
Readable and maintainable code is prioritized.

Large files are avoided. Features are organized into modules such as:
User Profile
- Cycle Tracking
- Period Logging
- Symptom Tracking
- Mood Tracking
- Cycle Prediction
- Fertility Window Estimation
- Daily Insights
- Health Education
- Analytics
- Settings
## Naming Conventions
- Files are named in kebab-case
- Components are named in PascalCase
- Functions are named in camelCase
- Constants are named in UPPER_SNAKE_CASE
- Variables are named in camelCase
# Data validation
User input is treated as untrustworthy.
All user input must be validated and sanitized before persistence.
Validation occurs on the server-side before menstrual data becomes permanent.
Data validation includes:
- cycle length range validation
- period duration validation
- symptom input validation
- mood input validation
- date validation
- duplicate entry prevention
## Health Data Privacy Rules
- All health data must be encrypted at rest and in transit.
- Users must have full control over their data, including the ability to export and delete it.
- No health data may be shared with third parties without explicit user consent.
- Data access must be logged and audited.
- Compliance with relevant privacy regulations (e.g., GDPR, HIPAA) is mandatory.
Sensitive information includes:
menstrual cycle history
ovulation predictions
fertility window estimates
symptom logs
mood records
## Health Insight Safety Rules
diagnose medical conditions
replace professional medical advice
present predictions as medical certainty
Cycle predictions must be labeled as estimates.
Example phrasing:
"Your next period is estimated to start around this date based on previous cycle patterns."
Health insights must remain supportive and non-alarming.

## User Interface Rules
UI styling follows the design tokens defined in:
design-tokens.tokens.json
Color usage must reference tokens defined in:
design-tokens.css
Typography must reference tokens defined in:
design-tokens.tokens.json
Spacings, border radii, shadows, and layout will use Tailwind CSS utility classes.
Color and typography must reference tokens defined in design tokens and must not use Tailwind color utilities.
1 hex color usage is prohibited.
The user interface must remain:
calm
supportive
non-clinical
easy to navigate
accessible

## Product Safety Rules
Sensitive notifications must be carefully designed.

Examples:
- period reminders
- fertility window notifications
- PMS insights
- Notifications must be:
- respectful
- private
- optional
- easy to disable

## AI Insight Rules
AI outputs must:
- remain supportive
- avoid medical diagnosis
- explain cycle phases clearly
- avoid alarming language
Example acceptable insight:
"You may experience lower energy during this phase of your cycle. Consider lighter activities and prioritize rest."
## Testing Expectations

- Each feature must include verification of:
- successful cycle logging workflow
- successful symptom tracking
- successful mood tracking
- correct cycle prediction calculations
- fertility window estimation accuracy
- invalid input behavior
- privacy enforcement
- edge case cycle patterns
- Edge cases include:
- irregular cycles
- long cycles
- short cycles
- missing cycle data
- inconsistent logging behavior
