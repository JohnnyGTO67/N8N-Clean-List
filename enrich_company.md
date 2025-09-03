# Design an N8N workflow to enrich company records from NocoDB

## Overview
Create an automated workflow that enriches incomplete company records by searching for missing information online and updating the database with structured data extracted by an LLM.

## System Components

### Automation Platform
- **N8N**: Workflow orchestration and automation

### Language Model
- **LM Studio**
  - URL: `10.0.0.240:1234`
  - Model: `openai/gpt-oss-20b`
  - Purpose: Extract and structure company data from search results

### Database
- **NocoDB**
  - Table ID: `mjqscixfx5f5wbn`
  - API Token: `iDWlgyfmsIgZsoOVTBZcn0emP3gA1WJm8rWF76G`
  - URL: `http://localhost:8088/`
  - **Schema**: Company, Address 1, Address 2, City, State, Zipcode, Phone, Website, Description, Class, Notes

### Search Engine
- **SearXNG**: Web search aggregation service
  - URL: `http://localhost:8080/`

## Workflow Logic

### 1. Data Retrieval
- Query NocoDB table for incomplete records (missing phone, street address, or website)
- Filter criteria: `WHERE Phone IS NULL OR Address_1 IS NULL OR Website IS NULL`
- Process in configurable batches (default: 10 records)
- Include Company name, City, and State for search context

### 2. Web Search
- For each company record, construct search queries:
  - Primary: `"{Company Name}" {City} {State} contact phone address`
  - Fallback: `"{Company Name}" {State} business information`
- Query SearXNG API to collect:
  - URLs (top 5-10 results)
  - Text snippets and descriptions
  - Handle rate limiting with exponential backoff

### 3. Data Enrichment
- Send search results to LLM with structured prompt:
  ```
  Extract company information from the following search results for: {Company Name}
  
  Search Results: {results}
  
  Return ONLY a JSON object with these fields (use null for missing data):
  {
    "phone": "formatted phone number",
    "address_1": "street address",
    "address_2": "suite/unit number if applicable", 
    "zipcode": "postal code",
    "website": "primary website URL",
    "description": "brief business description (2-3 sentences)"
  }
  ```
- Parse and validate LLM response
- Sanitize extracted data (phone formatting, URL validation, etc.)

### 4. Database Update
- Update NocoDB records with enriched data
- Only update fields that were previously empty
- Log successful updates and failures
- Preserve existing data integrity

## Technical Requirements

### Built-in Nodes Usage
- **NocoDB Node**: Database operations
- **HTTP Request Node**: SearXNG API calls and LLM requests
- **Code Node**: Data processing and validation
- **Schedule Trigger**: Automated execution
- **Switch Node**: Conditional logic and error routing
- **Set Node**: Data transformation
- **Wait Node**: Rate limiting compliance

### Configuration & Security
- **Environment Variables** (no hardcoded values):
  - `NOCODB_API_TOKEN`
  - `NOCODB_BASE_URL` 
  - `SEARXNG_BASE_URL`
  - `LLM_API_URL`
  - `BATCH_SIZE` (default: 10)
  - `SEARCH_DELAY` (default: 2000ms)
  - `MAX_RETRIES` (default: 3)

### Error Handling & Resilience
- **Retry Logic**: Exponential backoff for failed API calls (3 attempts)
- **Rate Limiting**: Configurable delays between requests (2-5 seconds)
- **Data Validation**: Verify extracted data format before database updates
- **Graceful Degradation**: Continue processing remaining records if individual records fail
- **Error Logging**: Capture and log all failures with context
- **Circuit Breaker**: Halt processing if error rate exceeds threshold (>50%)

### Monitoring & Documentation
- **Progress Tracking**: Log batch processing status
- **Performance Metrics**: Track processing time per record
- **Success Rates**: Monitor enrichment success percentage
- **Node Documentation**: Each node includes descriptive comments explaining purpose
- **Workflow Export**: JSON includes comprehensive documentation and setup instructions

## Success Criteria
- Successfully enrich 80%+ of incomplete company records
- Process batches without rate limiting violations
- Maintain data integrity (no overwrites of existing data)
- Handle failures gracefully without workflow termination
- Complete processing within reasonable time constraints (< 5 minutes per 100 records)