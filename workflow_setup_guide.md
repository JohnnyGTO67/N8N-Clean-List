# N8N Company Enrichment Workflow Setup Guide

## Overview
This guide helps you install and configure the company enrichment workflow in N8N.

## Prerequisites
- N8N instance running (self-hosted or cloud)
- NocoDB instance with company data
- SearXNG search instance
- LM Studio with LLM model running

## Installation Steps

### 1. Import Workflow
1. Open your N8N instance
2. Go to Workflows → Import from File
3. Select `company_enrichment_workflow.json`
4. Click Import

### 2. Configure Environment Variables
Set these environment variables in your N8N instance:

```bash
# NocoDB Configuration
NOCODB_BASE_URL=http://localhost:8088
NOCODB_BASE_ID=your_actual_base_id
NOCODB_TABLE_ID=mjqscixfx5f5wbn
NOCODB_API_TOKEN=your_actual_api_token

# SearXNG Configuration  
SEARXNG_BASE_URL=http://localhost:8080

# LLM Configuration
LLM_API_URL=http://10.0.0.240:1234

# Processing Settings
BATCH_SIZE=10
SEARCH_DELAY=2000
MAX_RETRIES=3
```

### 3. Set Up Credentials
Create NocoDB credentials in N8N:
1. Go to Settings → Credentials
2. Add New Credential → NocoDB
3. Configure with your NocoDB details

### 4. Test Components

#### Test NocoDB Connection
1. Open "Fetch Incomplete Records" node
2. Click "Test Step"
3. Verify it returns company records

#### Test SearXNG
1. Open "Search SearXNG" node  
2. Test with a sample company query
3. Verify search results are returned

#### Test LLM Integration
1. Open "Extract Data with LLM" node
2. Test with sample search results
3. Verify structured data extraction

### 5. Configure Schedule
1. Open "Schedule Trigger" node
2. Set desired frequency (default: hourly)
3. Activate workflow

## Workflow Features

### Automatic Processing
- Triggers every hour by default
- Processes incomplete company records
- Handles rate limiting and retries
- Updates only empty fields

### Error Handling
- Retries failed API calls (3 attempts)
- Continues processing if individual records fail
- Logs all errors and successes
- Rate limiting compliance

### Data Validation
- Cleans phone numbers and URLs
- Validates extracted data format
- Prevents overwriting existing data
- Sanitizes input for security

### Monitoring
- Comprehensive logging at each step
- Success/failure tracking
- Performance metrics
- Processing status updates

## Troubleshooting

### Common Issues

#### "No Records Found"
- Check NocoDB connection and credentials
- Verify table ID and field names
- Ensure records have missing data to process

#### "Search Timeout" 
- Increase SEARCH_DELAY environment variable
- Check SearXNG instance is running
- Verify network connectivity

#### "LLM Extraction Failed"
- Check LM Studio is running and accessible
- Verify model name matches configuration
- Increase timeout if needed

#### "Database Update Failed"
- Verify NocoDB API token permissions
- Check field names match database schema
- Ensure write access to table

### Performance Optimization

#### For Large Datasets
- Reduce BATCH_SIZE to 5-8 records
- Increase SEARCH_DELAY to 3000ms
- Process during off-peak hours

#### For Rate Limiting
- Increase delays between requests
- Use multiple SearXNG instances
- Implement queue-based processing

## Monitoring Dashboard

Track these metrics:
- **Processing Rate**: Records per hour
- **Success Rate**: % of successful enrichments  
- **Error Rate**: % of failed attempts
- **Data Quality**: Fields successfully populated

## Security Considerations

- Store all credentials securely in N8N
- Use environment variables for configuration
- Regularly rotate API tokens
- Monitor for unusual activity
- Implement access controls

## Maintenance

### Weekly Tasks
- Review error logs
- Check processing performance
- Verify data quality
- Update search queries if needed

### Monthly Tasks  
- Analyze enrichment success rates
- Optimize LLM prompts
- Review and update field mappings
- Performance tuning

## Support

For issues or questions:
1. Check N8N execution logs
2. Verify all environment variables
3. Test individual nodes
4. Review this documentation
5. Check component status (NocoDB, SearXNG, LLM)