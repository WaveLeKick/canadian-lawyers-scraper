[Canadian Lawyers Scraper](https://apify.com/agenscrape/canadian-lawyers-scraper?fpr=data)

# Canadian Lawyers & Law Firms Scraper

Extract 50,000+ lawyers and law firms from Canadian Law List, Canada's premier legal directory. Get comprehensive contact details, areas of practice, and firm affiliations across all provinces and territories.

## Features

- **50,000+ Legal Professionals** - Access the complete Canadian Law List directory
- **Two Search Types** - Lawyers or Law Firms
- **All Provinces & Territories** - Target specific regions or scrape nationwide
- **Real-time Results** - Data pushed immediately as scraped
- **Auto Deduplication** - No duplicate records
- **Comprehensive Data** - Contact info, bar admission, areas of practice, and more

## Input Options

| Parameter | Type | Description |
| --- | --- | --- |
| `searchType` | string | "lawyers" or "firms" |
| `provinces` | array | Canadian provinces to search (empty = all) |
| `maxResults` | integer | Max results (0 = unlimited for paid users) |

### Available Provinces

| Code | Province/Territory |
| --- | --- |
| NL | Newfoundland and Labrador |
| NS | Nova Scotia |
| PE | Prince Edward Island |
| NB | New Brunswick |
| QC | Quebec |
| ON | Ontario |
| MB | Manitoba |
| SK | Saskatchewan |
| AB | Alberta |
| BC | British Columbia |
| NT | Northwest Territories |
| YT | Yukon Territory |
| NU | Nunavut |

## Output Fields

### Lawyer Fields

| Field | Description |
| --- | --- |
| `name` | Full name of the lawyer |
| `calledToBar` | Bar admission year and province |
| `firm` | Law firm name |
| `firmUrl` | URL to firm profile |
| `jobTitle` | Position at firm |
| `address` | Street address |
| `city` | City |
| `province` | Province |
| `postalCode` | Postal code |
| `phone` | Phone number |
| `fax` | Fax number |
| `email` | Email address |
| `website` | Personal/firm website |
| `linkedin` | LinkedIn profile |
| `twitter` | Twitter profile |
| `areasOfPractice` | Practice areas |
| `profile` | Professional bio |

### Firm Fields

| Field | Description |
| --- | --- |
| `name` | Firm name |
| `address` | Street address |
| `city` | City |
| `province` | Province |
| `postalCode` | Postal code |
| `phone` | Phone number |
| `fax` | Fax number |
| `website` | Firm website |
| `linkedin` | LinkedIn page |
| `twitter` | Twitter profile |
| `profile` | Firm description |
| `lawyers` | List of lawyers at firm |
| `lawyerCount` | Number of lawyers |

## Example Output (Lawyer)

```
{
    "name": "Katherine M. Bayer",
    "calledToBar": "2014 (MB)",
    "firm": "Taylor McCaffrey LLP",
    "jobTitle": "Associate",
    "address": "2200-201 Portage Ave.",
    "city": "Winnipeg",
    "province": "Manitoba",
    "postalCode": "R3B 3L3",
    "phone": "204-988-0462",
    "fax": "204-953-7239",
    "email": "kbayer@tmlawyers.com",
    "website": "http://www.tmlawyers.com",
    "areasOfPractice": "Corporate & Commercial Law; Intellectual Property; Information Technology Law",
    "type": "Lawyer"
}
```

## Usage Limits

- **Free users**: 20 results
- **Paid users**: Unlimited (set maxResults to 0)

## Data Source

Canadian Law List - Canada's premier directory for legal professionals since 1883.