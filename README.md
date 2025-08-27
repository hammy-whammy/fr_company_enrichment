# Company API Enrichment Tool

A modular Python tool that enriches Excel/CSV files containing SIREN numbers with company information from the French government API and activity code descriptions.

## Features

- ✅ **Multi-format Support**: Handles .xlsx, .xlsm, .xlsb, and .csv files
- ✅ **Interactive CLI**: Simple interface for non-technical users
- ✅ **Multi-sheet Support**: Select from multiple Excel sheets
- ✅ **Flexible Column Selection**: Choose any column containing SIREN data
- ✅ **Data Validation**: Cleans and validates SIREN/SIRET numbers (9 or 14 digits)
- ✅ **Duplicate Caching**: Avoids redundant API calls for the same SIREN
- ✅ **Activity Code Mapping**: Maps activity codes to French descriptions
- ✅ **Error Handling**: Comprehensive error messages for invalid data
- ✅ **Progress Tracking**: Real-time progress updates and detailed logging
- ✅ **Rate Limiting**: Respects API limits (5 calls/second)

## Requirements

```bash
pip install -r requirements.txt
```

## Usage

```bash
python3 company_api_enrichment.py
```

### Interactive Steps:
1. **Enter file path**: Provide path to your Excel/CSV file
2. **Select sheet**: Choose sheet (for Excel files with multiple sheets)
3. **Select SIREN column**: Choose which column contains SIREN numbers
4. **Confirm and process**: Review configuration and start enrichment

## Output

The tool creates a new file with `_enriched` suffix containing three additional columns:
- **API Company Name**: Company name from French government API
- **Activity Code**: NAF activity code
- **Activity Code Description**: French description of the activity code

### Example Output:
```csv
Company Name,SIREN,Location,Revenue,API Company Name,Activity Code,Activity Code Description
Test Company,552032534,Paris,1000000,DANONE,70.10Z,Activités des sièges sociaux
```

## Architecture

The tool is built with modular OOP design:

- **FileHandler**: Multi-format file I/O operations
- **UserInterface**: CLI interaction management
- **DataValidator**: SIREN data validation and cleaning
- **SIRENCache**: Duplicate detection and caching
- **APIClient**: French government API integration
- **ActivityCodeMapper**: Activity code to description mapping
- **DataEnricher**: Main orchestration class

## Error Handling

- **Invalid SIREN**: `Error! Invalid SIREN` for malformed numbers
- **API Issues**: `Error! Server Issue` for network/API problems
- **Missing Descriptions**: `Error! No description found` for unmapped activity codes
- **Processing Failures**: `Error! Processing Failed` for unexpected errors

## Logging

Detailed logging to `api_enrichment.log`:
```log
Row 1: SUCCESS | SIREN: 552032534 | Company: DANONE | Description: Mapped
Row 2: INVALID | Original: '123' | Result: Invalid SIREN
Row 3: CACHED | SIREN: 552032534 | Company: DANONE | Description: Mapped
```

## Performance Features

- **Smart Caching**: Eliminates duplicate API calls
- **Rate Limiting**: Prevents API throttling
- **Progress Indicators**: Shows completion percentage
- **Batch Processing**: Handles large files efficiently
- **Memory Optimization**: Efficient data structures for mapping
- **Embedded Mapping**: 1,632 NAF activity codes embedded for instant lookup

## Embedded Activity Code Mapping

The tool includes a complete embedded mapping of French NAF activity codes:
- **1,632 total entries** covering all official activity codes
- **Multiple format support**: Handles codes with/without leading zeros (e.g., "01.11Z", "1.11Z")
- **Intelligent normalization**: Automatically matches various code formats
- **No external files**: All mapping data embedded directly in the Python code
- **Instant lookup**: No file I/O overhead for activity code descriptions

## Data Sources

- **Company Data**: French government API (recherche-entreprises.api.gouv.fr)
- **Activity Codes**: Complete NAF code mapping (1,632 entries) embedded directly in the application
- **Single File Deployment**: All functionality contained in one Python file with no external dependencies

## Configuration

The tool automatically handles:
- SIREN normalization (removes spaces, handles leading zeros)
- Rate limiting (5 API calls per second)
- Output file naming (`original_name_enriched.ext`)
- Encoding issues (French characters preserved with fallbacks)

## Supported SIREN Formats

- **9 digits**: SIREN numbers (e.g., 552032534)
- **14 digits**: SIRET numbers (e.g., 55203253400123)
- **Flexible formatting**: Handles spaces and leading zeros (e.g., "775 661 497", "01.11Z")

## Notes

- **Single File Solution**: Complete functionality in one Python file (company_api_enrichment.py)
- **Embedded Mapping**: All 1,632 NAF activity code descriptions included in the code
- **No External Dependencies**: Beyond standard Python libraries, no additional files required
- Original file formatting is preserved in the output
- The tool creates a new output file without overwriting the original
- Activity code mapping includes normalization for leading zeros and decimal places
