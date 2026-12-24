# AI Lead Finder & Qualifier (n8n)

An automated workflow that finds business leads on Google Maps, scores them with AI and saves them to Google Sheets every week.

![Workflow](screenshot.png)

## The problem
Sales teams spend hours searching for phone numbers and calling businesses that were never a good fit.

## The solution
This workflow builds the lead list automatically and scores every lead, so the sales team knows who to contact first.

## How it works
1. **Weekly trigger:** runs every Monday at 9 AM
2. **Read data:** loads existing leads and pending searches from Google Sheets
3. **Pick searches:** takes 3 pending searches per run and marks them as done
4. **Scrape:** collects matching businesses from Google Maps through the Apify API
5. **Clean:** tidies the data and removes duplicate leads
6. **Score:** an AI model (through OpenRouter) rates each lead
7. **Save:** adds the scored leads to Google Sheets

## Key features
- Runs on a schedule with no manual work
- Checks existing leads to avoid duplicates
- Processes searches in small batches to control API usage
- Search list is managed from a simple Google Sheet

## Tools used
n8n, Apify, OpenRouter (AI model), Google Sheets, JavaScript

## Setup
1. Download `workflow.json` and import it into n8n
2. Add your own Google Sheets, Apify and OpenRouter credentials
3. Connect your own Google Sheet for searches and leads
4. Run it once manually to test, then publish it

## Status
Working project. No real lead data or API keys are included.

## Author
**Marium Irfan**, AI Automation Specialist

[Connect with me on LinkedIn](https://www.linkedin.com/in/marium-irfan/)
