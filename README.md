#  FXRateBot — UiPath RPA Project

An automated RPA bot that extracts Historical Foreign Exchange Rates from the Bank of Thailand website, exports data to Excel, and delivers it via email — built with UiPath Studio.

---

## Project Overview

| Item | Detail |
|---|---|
| **Bot Name** | FXRateBot |
| **Platform** | UiPath Studio (Community Edition) |
| **Browser** | Microsoft Edge |
| **Target Website** | [Bank of Thailand — FX Rates](https://www.bot.or.th/en/statistics/exchange-rate.html) |
| **Currencies** | dynamic |
| **Output** | `Exchange_Rate.xlsx` |
| **Delivery** | Email via Microsoft Outlook |

---

##  Project Structure

```
FXRateBot/
├── Main.xaml              # Orchestrator — reads config, invokes sub-workflows
├── GetFXData.xaml         # Web scraping — extracts FX rate tables from BOT website
├── WriteExcel.xaml        # Excel writer — exports data to .xlsx with separate sheets
├── Config/
│   └── Config.xlsx        # All configurable parameters (URL, currencies, dates, email)
├── Output/                # Generated Excel reports
├── Logs/                  # UiPath log files
└── Screenshots/           # Error screenshots for debugging
```

---

##  Workflow Design

### Main.xaml
- Reads all configuration from `Config/Config.xlsx`
- Builds a dictionary of settings
- Parses currency list from comma-separated string
- Invokes `GetFXData.xaml` → `WriteExcel.xaml` → Sends email
- Full Try/Catch/Finally with error logging and screenshot capture

### GetFXData.xaml
- Opens Bank of Thailand FX Rate page via Edge browser
- Removes default selected currencies using a While loop
- Selects target currencies from dropdown
- Sets date range using JavaScript injection (React DatePicker workaround)
- Clicks GO and waits for data to load
- Loops through each currency tab and extracts table data
- Returns a `List<DataTable>` ordered by currency

### WriteExcel.xaml
- Creates output directory if not exists
- Loops through each DataTable and writes to a separate Excel sheet
- Sheet names match currency codes (USD, GBP, SGD, JPY, EUR)

---

## Configuration

All parameters are stored in `Config/Config.xlsx` under the `Settings` sheet — **no hardcoded values in source code**.

| Name | Example Value | Description |
|---|---|---|
| URL | `https://www.bot.or.th/...` | Target website URL |
| Currencies | `USD,GBP,SGD,JPY,EUR` | Comma-separated currency list |
| StartDate | `01-12-2024` | Start date (dd-MM-yyyy) |
| EndDate | `31-12-2024` | End date (dd-MM-yyyy) |
| OutputPath | `Output\` | Relative path for Excel output |
| ExcelFileName | `Exchange_Rate.xlsx` | Output filename |
| EmailTo | `recipient@example.com` | Primary email recipient |
| EmailCC | _(optional)_ | CC recipients |
| EmailSubject | `[FX Rate Report] December 2024` | Email subject line |
| EmailBody | _(message text)_ | Email body text |

---

## How to Run

### Prerequisites
- UiPath Studio (Community Edition or above)
- Microsoft Edge browser
- Microsoft Outlook (desktop app, logged in)
- UiPath packages: `UIAutomation`, `Excel Activities`, `Mail Activities`

### Steps

1. Clone this repository
```bash
git clone https://github.com/kongchanakulyanisa-bit/FXRateBot.git
```

2. Open `FXRateBot` folder in UiPath Studio

3. Update `Config/Config.xlsx` with your email address

4. Open Microsoft Edge and navigate to the BOT website once (for browser attach)

5. Press **F5** or click **Run** from `Main.xaml`

---

## Error Handling

- **Try/Catch** implemented in all 3 workflows
- Error messages logged at `Fatal` level
- Screenshot automatically captured on failure → saved to `Screenshots/`
- Finally block logs workflow end time regardless of success or failure

---

## Output Example

`Exchange_Rate.xlsx` contains 5 sheets:
Example
| Sheet | Content |
|---|---|
| USD | Daily USD/THB rates for Dec 2024 |
| GBP | Daily GBP/THB rates for Dec 2024 |
| SGD | Daily SGD/THB rates for Dec 2024 |
| JPY | Daily JPY/THB rates for Dec 2024 |
| EUR | Daily EUR/THB rates for Dec 2024 |

Each sheet contains: **Period**, **Buying Rates Sight Bill**, **Buying Rates Transfer**, **Average Selling Rates**

---

## Technical Highlights

- **Dynamic configuration** — all parameters (URL, currencies, dates, email) loaded from external Config file, zero hardcoding
- **React DatePicker workaround** — uses JavaScript injection via `Inject JS Script` activity to set dates on React-based date inputs
- **Robust chip removal** — While loop with Check App State dynamically removes all default selected currencies before re-selecting
- **Structured logging** — Info/Fatal log levels with timestamps throughout all workflows
- **Separation of concerns** — scraping, writing, and orchestration are cleanly separated into 3 workflows



