# Real Estate AI Analyst

## Project Overview
This project provides a Claude Code-powered Real Estate Investment Analysis system using 5 parallel AI agents.

## Skills Available
All skills live in the `skills/` directory and are auto-loaded when you run `claude` in this folder.

| Slash Command | Description |
|---------------|-------------|
| `/real-estate-analyze [address]` | Full 5-agent property analysis |
| `/real-estate-report-pdf` | Compile last analysis into a PDF-ready report |
| `/real-estate-rental [address]` | Rental income & cash flow analysis only |
| `/real-estate-neighborhood [address]` | Neighborhood quality report only |

## Usage Examples

```
/real-estate-analyze 123 Main Street, Austin, TX 78701
/real-estate-rental 456 Oak Ave, Nashville, TN 37201
/real-estate-neighborhood 789 Pine Rd, Phoenix, AZ 85001
/real-estate-report-pdf
```

## Environment Setup
Set your Anthropic API key before running:
```bash
export ANTHROPIC_API_KEY=your_key_here
```

Or add it to a `.env` file (never commit this file).
