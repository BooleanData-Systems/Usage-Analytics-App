# Usage Analytics Accelerator

AI-powered product usage analytics platform built as a Snowflake Native App. Connect your user, session, and feature data for real-time insights across engagement, adoption, retention, and churn.

## Features

### Metrics Dashboard
- **Overview**: Total users, sessions, events, engagement score, user category distribution, new vs returning users
- **Feature Adoption**: Adoption percentages per feature, premium vs core breakdown, total events per feature
- **Engagement Scoring**: Composite 0-100 score based on session frequency (25%), features used (25%), session duration (25%), recency (25%). Categories: Power User (≥60), Casual User (≥30), At-Risk (<30)
- **Cohort Retention**: Weekly cohort heatmap showing retention at each week since signup
- **Churn Signals**: Risk classification (High/Medium/Low/Healthy) based on days inactive, scatter plot of inactivity vs sessions

### AI & Tools
- **AI Summary**: Executive overview with Cortex AI-powered recommendations across Retention, Growth, Adoption, and Revenue
- **AI Chatbot**: Free-form Q&A about your usage data powered by Snowflake Cortex
- **Feature Recommendation**: Co-usage pattern detection for "users who use X also use Y" recommendations

## Required Data Tables

After installing, bind these 4 table references to your data:

| Reference | Key Columns |
|-----------|-------------|
| Users Table | USER_ID, SIGNUP_DATE, PLAN_TYPE, USERNAME (opt), EMAIL (opt), USER_SEGMENT (opt) |
| Features Table | FEATURE_ID, FEATURE_NAME, FEATURE_CATEGORY (opt), RELEASE_DATE (opt), IS_PREMIUM (opt) |
| Sessions Table | SESSION_ID, USER_ID, SESSION_START, SESSION_END (opt), ACTIONS_COUNT (opt), DURATION_SECONDS (opt) |
| Usage Events Table | EVENT_ID, USER_ID, FEATURE_ID, EVENT_TYPE (opt), EVENT_TIMESTAMP (opt), SESSION_ID (opt), DURATION_SECONDS (opt) |

## Permissions

The app requests SELECT access on bound tables. All analytics run in-place on your Snowflake warehouse. Cortex AI features (AI Summary, Chatbot, Recommendations) require the **Cortex User** database role — grant it via the **Permissions** tab in Snowsight after installation.

## Version History

| Version | Date | Notes |
|---------|------|-------|
| 1.0.0 | 2026-05-04 | Initial marketplace release |
