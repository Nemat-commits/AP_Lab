# Presentation guide — PC Builder & Hardware Compatibility Checker

## 1. Explain and demonstrate it without code

### The idea

Buying PC parts separately is difficult because a low price does not guarantee that the parts work together. Our offline Windows application lets a user select eight components, see compatibility messages, estimate power requirements, and record local prices in Pakistani rupees. It is a planning aid, not a guarantee that a real PC will work.

### Before the presentation

1. Download the **PCBuilder-Windows-x64** artifact from the latest successful Windows workflow run on the project branch. GitHub's artifact is a ZIP that contains the application ZIP: extract both. Keep the resulting `Data` folder beside `PCBuilder.Desktop.exe`.
2. On the actual 64-bit Windows presentation laptop, launch the executable and check that the logo, eight component rows and budget slider appear. The package includes the .NET runtime and works offline after extraction. It is unsigned; Windows may display a SmartScreen warning.
3. Test the projector, resolution, mouse and app scaling. Prepare a second local copy of the extracted folder and this guide; the GitHub artifact expires. Copy any demonstration build JSON separately. Custom parts are stored in `%LOCALAPPDATA%\PCBuilder\custom_parts.json` for the logged-in Windows user, so they do not automatically accompany the executable.
4. Check the real machine's available permissions and practice opening and saving a file. Automated tests exercise the window and data services, but not a human-operated file dialog or every display setup.

### Suggested 3–5 minute demonstration

1. **Introduce:** Show the logo, budget panel, selected-parts overview, component rows, status banner and power/price footer. Explain that an empty build is not yet a complete compatible PC.
2. **Budget build:** Set a target such as PKR 200,000 using the slider and click **Generate compatible build**. Wait for the search, then show all eight part names, the total and the difference from the target. Change the target and generate again, confirming replacement. The app returns a sampled match, not necessarily the global optimum.
3. **Compatibility:** Open **Filter parts** and select **All brands**, **All sockets** and **Any price**, or click **Clear filters**. Select the AMD Ryzen 5 1600X CPU and an AM5 motherboard such as MSI B650M. The banner should show an incompatible socket message, R-01. Select an AM4 motherboard such as MSI B450M PRO-VDH MAX to remove that mismatch; other selected components may still have their own messages.
4. **Local pricing:** Enter a different amount in the CPU's **Your price** box; the total changes. Empty the box to restore the catalog price. Prices and specifications are examples and should be checked against actual shops and the exact part revision.
5. **Save and reset:** Save the build as JSON to a known location. Click **CLEAR ALL FIELDS**, confirm, and show that the selected parts, price overrides, filters and budget reset. Open the saved JSON to restore the build and its price overrides. Reset does not delete saved files or custom parts.

### Key limitations to say aloud

- The ten rules are simplified checks; BIOS versions, GPU power connectors, case radiators, exact dimensions and other real-world constraints are not fully checked. CPU/GPU wattage plus 60 W is an estimate, not a measured load.
- The catalog has 161 illustrative entries (at least 20 per category). Real prices and model-specific specifications vary; the app does not access live retailers or the internet.
- The budget builder samples 2,500 possible builds; it may return a result outside 10% and does not rank parts by gaming performance or prove the best possible price.

## 2. Technical talking points and viva preparation

### Architecture

The app is C# 12 / .NET 8 WPF using MVVM and local JSON. `MainWindow.xaml` is the view, `MainViewModel` and slot view models hold UI state and commands, domain models represent components and builds, and services perform compatibility checking, budget sampling, and persistence. WPF bindings update displayed values as users make changes. The logo is embedded as a WPF resource and Windows executable icon; the original logo image was AI-generated for this project.

### Object-oriented programming

`HardwareComponent` is an **abstract class**. Eight concrete types inherit from it, including `CpuComponent`, `GpuComponent` and `RamComponent`. Each implements `GetSummary()`, an example of **polymorphism**. Typed properties contain relevant specifications, while `PCBuild` **composes** up to eight component objects. `CompatibilityChecker` acts as a stateless service over a build. `CatalogService` serializes, restores and queries the components.

### Calculation and rules

```text
Effective price = custom price when provided, otherwise catalog price
Build total     = sum of all selected effective prices
Estimated power = CPU TDP + GPU TDP + 60 W (when CPU or GPU is selected)
Recommended PSU = ceiling(estimated power × 1.30)
```

For example, 90 W CPU + 220 W GPU + 60 W = 370 W estimated; the recommendation is 481 W. R-10 reports an error below 370 W, a warning from 370 W to below 481 W, and no R-10 issue at 481 W or above. Other rules cover socket, RAM generation and limits, RAM speed, board and GPU fit, cooler fit and thermal rating, and storage ports. Missing parts skip their pairwise checks, so a green partial build is not a completed build.

### Budget, data and testing

The budget service samples compatible combinations using a fixed random seed and selects the closest sampled total, preferring the lower-priced result on a tie. It runs off the UI thread and discards results if the user changes the build or target during the search. Catalog and custom parts are local JSON; saved build JSON includes chosen specifications and price overrides. File writes use a temporary file and replacement to reduce partial-write risk.

`Tests/Program.cs` exercises the rules, boundary cases, catalog, budget and persistence. `SmokeTests/Program.cs` opens the WPF window on a Windows CI runner and checks controls, repeat generation, filtering and reset. Run them with:

```powershell
dotnet run --project Tests/PCBuilder.Tests.csproj
dotnet run --project SmokeTests/PCBuilder.SmokeTests.csproj
```

The complete case summary and remaining manual checks are in `TEST_REPORT.md`; `README.md` contains setup, user and technical information. CI results show what was actually tested—do not claim a manual hardware, accessibility, or real-market-price validation unless the team performs it.
