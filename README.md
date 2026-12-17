# Microsoft Rewards Automator | MSAutomator

A lightweight and fast application written in C# that uses Selenium WebDriver to automate daily point collection on Microsoft Rewards. Designed with multi-account and multithreading support to run multiple sessions simultaneously and independently.

---

## Key Features

* **Full Automation:** Completes available daily tasks and performs **Bing searches** to collect all daily points using Mobile Phone and Microsoft Edge emulation**.
* **Multi-Account Support:** Easily manage multiple accounts through an external configuration file.
* **Multithreaded Execution:** Processes multiple accounts in parallel using user-configurable threads, drastically reducing execution time.
* **Headless Mode:** Option to run browser instances in the background without opening visible windows.
* **Random Delays (Human-like delays):** Randomized wait intervals between searches to simulate human behavior.
* **Logging:** Clear console output to monitor the status and any errors for each thread.

---

## Prerequisites

* [.NET 8.0 SDK](https://dotnet.microsoft.com/download) (or later)
* [Google Chrome](https://www.google.com/chrome/) or [Microsoft Edge](https://www.microsoft.com/edge) installed
* Compatible WebDriver (automatically managed by Selenium Manager in recent versions)

---

## Installation & Configuration

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/microsoft-rewards-automator.git
   cd microsoft-rewards-automator
   ```

2. **Restore NuGet packages and build:**
   ```bash
   dotnet restore
   dotnet build --configuration Release
   ```

3. **Configure accounts:**
   Create or edit the `appsettings.json` file in the root directory:
   ```json
   {
     "MaxThreads": 3,
     "Headless": true,
     "MinDelayMs": 3000,
     "MaxDelayMs": 7000,
     "Accounts": [
       {
         "Email": "account1@outlook.com",
         "Password": "password1"
       },
       {
         "Email": "account2@outlook.com",
         "Password": "password2"
       }
     ]
   }
   ```

---

## Usage

Run the program from the command line:

```bash
dotnet run --configuration Release
```

The program will launch up to `MaxThreads` browser instances in parallel, processing the account queue until all tasks are completed.

---

## Disclaimer

This project was developed strictly for **educational purposes** to demonstrate the use of Selenium WebDriver and concurrent programming (multithreading) in C#. The use of bots or automation tools may violate the [Microsoft Services Agreement](https://www.microsoft.com/en-us/servicesagreement/) and result in account suspension. The author assumes no responsibility for any misuse of this software.

---

## License

Distributed under the **MIT** License. See the `LICENSE` file for more information.
