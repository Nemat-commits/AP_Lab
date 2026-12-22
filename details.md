# PC Builder & Hardware Compatibility Checker — Project Details

Use this guide in three passes:

1. [Simple explanation and features](#1-simple-explanation-and-features)
2. [Code explained in chunks](#2-code-explained-in-chunks)
3. [25 short viva questions and answers](#3-25-short-viva-questions-and-answers)

## 1. Simple explanation and features

### What is the project?

This is an **offline Windows desktop application** for planning a computer before buying its parts. A user can choose components, check a set of compatibility rules, estimate power needs, and work with prices in Pakistani rupees (PKR).

**Problem:** A CPU, motherboard, RAM and other parts may each be good on their own but may not work together. Local prices also change, so a fixed price list may be inaccurate.

**Solution:** Put the parts, compatibility checks, power estimate and editable prices together in one easy-to-use tool. The app does not need an internet connection to operate.

### What can the user do?

| Feature | Simple explanation |
|---|---|
| Choose eight parts | Select a CPU, motherboard, GPU, RAM, storage drive, PSU, case and CPU cooler. |
| Browse the catalog | Choose from 161 sample items, with at least 20 in each category. |
| Check compatibility | The app checks ten rules and displays errors or warnings as selections change. |
| See selected parts | The summary shows the current parts above the selection table. |
| Filter choices | Use dropdowns for brand, socket and maximum price. Filters affect choices, not the budget generator. |
| Enter local prices | Enter a custom price beside a selected part. Leave it blank to use the catalog price. |
| Add custom parts | Enter the name, price and required specifications of a part not already in the catalog. |
| Build by budget | Use the slider or enter a target amount; the app suggests a compatible eight-part build close to it. |
| Estimate power | View estimated load and a PSU recommendation with 30% headroom. |
| Save and open | Save a build to JSON and open it later, including its custom prices. |
| Clear all fields | After confirmation, reset selections, overrides, filters and the target. Saved builds and custom parts are not deleted. |

### Understanding the status banner

- **Compatible:** No defined rule has reported an issue so far.
- **Warning:** There is an advisory, such as RAM above the motherboard's listed speed or limited PSU headroom.
- **Incompatible:** At least one rule reports a problem, such as a CPU/motherboard socket mismatch.

A green banner on an **incomplete** build does not prove that the PC is complete or fully compatible. Rules that need a missing part are skipped.

### How the numbers work

- **Effective part price:** The entered custom price if available; otherwise, the catalog price.
- **Total:** Sum of the effective prices of selected parts.
- **Estimated power:** CPU TDP + GPU TDP + 60 W for the rest of the system, when a CPU or GPU is selected.
- **Recommended PSU:** Estimated power × 1.30, rounded up.

Example: CPU 90 W + GPU 220 W + 60 W = **370 W** estimated. With 30% headroom, the recommended PSU is **481 W**.

### Important limitations

The catalog prices and some specifications are **illustrative**, not live shop data. The ten rules do not cover every real-world issue, such as BIOS support, exact GPU connector requirements or every cooler mounting kit. The budget builder samples combinations; it does not guarantee the cheapest or fastest possible build. Check actual prices and exact product specifications before buying.

### How to run it

Download the `PCBuilder-Windows-x64` artifact from the successful GitHub Actions run, extract the downloaded ZIP and then the application ZIP inside it, and run `PCBuilder.Desktop.exe`. Keep the included `Data` folder beside the EXE. The self-contained package is for **64-bit Windows** and does not require a separate .NET installation. It is unsigned, so Windows may show a SmartScreen warning. Test it on the actual presentation computer before presenting.

---

## 2. Code explained in chunks

> The snippets below are short excerpts from the project, formatted for readability. File names and function names are included so you can find the complete implementation.

### 2.1 Project map and architecture

```text
MainWindow.xaml / Views/      → WPF screens and controls
ViewModels/                  → UI state, bindings and commands
Domain/Models.cs             → Hardware classes and PCBuild
Services/                    → Compatibility, budget, validation, JSON
Data/hardware_catalog.json   → Offline example hardware catalog
Tests/ and SmokeTests/       → Domain and Windows UI checks
```

The app follows **MVVM**:

1. **Model:** Represents hardware and build data.
2. **View:** The WPF/XAML user interface.
3. **ViewModel:** Connects the interface to the data and services.

For example, when a part changes, the view model updates the build, asks the compatibility checker to evaluate it and notifies the view to refresh.

### 2.2 Hardware model — abstraction, inheritance and polymorphism

**File:** `Domain/Models.cs`  
**Main classes:** `HardwareComponent`, `CpuComponent`, `MotherboardComponent`, `GpuComponent`, `RamComponent`, `StorageComponent`, `PsuComponent`, `CaseComponent`, `CpuCoolerComponent`.

```csharp
public abstract class HardwareComponent
{
    public string Name { get; set; } = "";
    public string Brand { get; set; } = "";
    public decimal PricePKR { get; set; }
    public decimal? CustomPricePKR { get; set; }
    public decimal EffectivePricePKR => CustomPricePKR ?? PricePKR;
    public abstract string GetSummary();
}
```

- `abstract` means this base type describes shared behavior and is not created directly.
- Each specific part **inherits** from `HardwareComponent` and adds its own data, such as CPU socket or GPU length.
- `GetSummary()` is implemented by each subclass. Calling the same method on different part types is an example of **polymorphism**.
- `decimal?` means the custom price can be a number or `null`. The `??` operator falls back to the catalog price when it is `null`.

### 2.3 Build and total price

**File:** `Domain/Models.cs`  
**Main class:** `PCBuild`  
**Main functions:** `GetSelectedComponents()`, `TotalPricePKR()`, `Set()` and `SetCustomPrice()`.

```csharp
public decimal TotalPricePKR() =>
    GetSelectedComponents().Sum(x => x.EffectivePricePKR);
```

`PCBuild` holds the eight selected parts. Empty slots are allowed. `GetSelectedComponents()` returns only selected parts; `Sum` is a LINQ operation that adds their effective prices. `Set()` assigns a component to its category's slot.

### 2.4 Compatibility and power calculations

**File:** `Services/CompatibilityChecker.cs`  
**Main functions:** `EvaluateBuild()`, `CalculateEstimatedPower()` and `CalculateRecommendedPsu()`.

```csharp
public int CalculateEstimatedPower(PCBuild b) =>
    b.Cpu is null && b.Gpu is null
        ? 0
        : (b.Cpu?.TdpWatts ?? 0) + (b.Gpu?.TdpWatts ?? 0) + 60;

public int CalculateRecommendedPsu(int watts) =>
    (int)Math.Ceiling(watts * 1.30m);
```

`?.` safely reads a value when a part exists; `?? 0` uses zero when it does not. `Math.Ceiling()` rounds up the recommended wattage.

`EvaluateBuild()` checks the ten rules and returns a `CompatibilityResult`, containing the overall status, issue and warning lists, and power figures. It gives errors priority over warnings. Missing inputs skip their related checks.

| Rule | What it checks | Result when the condition is not met |
|---|---|---|
| R-01 | CPU and motherboard socket | Incompatible |
| R-02 | RAM and motherboard generation | Incompatible |
| R-03 | RAM module count and capacity limits | Incompatible |
| R-04 | RAM speed above board maximum | Warning |
| R-05 | Motherboard form factor and case | Incompatible |
| R-06 | GPU length and case clearance | Incompatible |
| R-07 | Cooler height and supported CPU socket | Incompatible |
| R-08 | Cooler thermal rating and CPU TDP | Warning |
| R-09 | NVMe M.2 or SATA port availability | Incompatible |
| R-10 | PSU wattage compared with estimated and recommended power | Incompatible below estimated; warning below recommended |

### 2.5 Budget build generator

**File:** `Services/BudgetBuildService.cs`  
**Main function:** `Suggest()`.

The function groups the catalog by category, then tries up to **2,500** combinations with a fixed random seed. It adds parts category by category and uses `EvaluateBuild()` to keep choices that currently have neither errors nor warnings. It compares each complete build's price with the target and returns a copy of the closest sampled build. Equal-distance ties favor the option at or below the target.

```csharp
var distance = Math.Abs(build.TotalPricePKR() - target);
if (distance < bestDistance)
{
    bestDistance = distance;
    best = build;
}
```

This excerpt shows the basic comparison; the full function also handles ties and copies the result. **It is a bounded sample, not an exhaustive search or a performance benchmark.** A result may be outside 10% of the target, and the interface tells the user when that happens.

**File:** `ViewModels/MainViewModel.cs`  
**Main function:** `GenerateBudgetBuildAsync()`.

The view model starts the search with `Task.Run()` so the WPF interface is not blocked. It checks whether the build or target changed while searching; if so, it discards the old result. Otherwise it sends the update back to the WPF dispatcher and applies it with `ApplyBuild()`.

### 2.6 Catalog, filtering and JSON persistence

**File:** `Services/CatalogService.cs`  
**Main functions:** `LoadCatalogFromJson()`, `FilterByCategory()`, `AddCustom()`, `Clone()`, `SaveBuildToJson()` and `LoadBuildFromJson()`.

- The seed catalog is stored in `Data/hardware_catalog.json`.
- `FilterByCategory()` uses LINQ operations such as `Where()` and `OrderBy()` to filter and sort in memory.
- `Clone()` creates a separate component so changing a build's price does not change the catalog entry.
- `SaveBuildToJson()` and `LoadBuildFromJson()` write and read build data with `System.Text.Json`. A saved build includes selected specifications and custom price overrides.
- Custom catalog items are saved locally at `%LOCALAPPDATA%\PCBuilder\custom_parts.json`. User build files are saved wherever the user chooses.
- Writes first use a temporary file and then replace the destination, reducing the chance of leaving a partially written file.

`HardwareComponent` uses `JsonPolymorphic` and `JsonDerivedType` attributes so the catalog can contain different hardware types in one JSON list while preserving their types.

### 2.7 Input validation and custom parts

**Files:** `Services/ComponentValidator.cs`, `Views/CustomPartWindow.xaml.cs`  
**Main functions:** `ComponentValidator.Validate()`, `CategoryChanged()` and `Save_Click()`.

The custom-part window changes its inputs based on the category. It parses entered values and asks the validator to reject invalid prices, unsafe numerical values and missing essential custom specifications. For example, a custom PSU cannot have a zero wattage rating. A valid custom part is added to the local catalog and can be selected in the build.

### 2.8 View models, commands and the interface

**Files:** `ViewModels/MainViewModel.cs`, `MainWindow.xaml`  
**Main functions:** `UpdateSlot()`, `Recalculate()`, `RefreshChoices()`, `ApplyBuild()`, `ClearFilters()`, `New()`, `Save()` and `Load()`.

- Each `SlotSelectorViewModel` manages a category's selected part, available choices and price entry.
- `UpdateSlot()` changes the build. `Recalculate()` runs the checker and notifies the interface about changed values.
- `RefreshChoices()` rebuilds the dropdown options when filters change while retaining the selected part.
- `ApplyBuild()` restores or applies a generated build. `New()` is used by **CLEAR ALL FIELDS** after confirmation.
- `Observable` implements `INotifyPropertyChanged`, allowing WPF bindings to refresh when properties change. `RelayCommand` connects buttons to actions through `ICommand`.
- `MainWindow.xaml` defines the slider, dropdowns, buttons, status banner, selected-part summary and power/price footer.

### 2.9 Tests and verification

**Files:** `Tests/Program.cs`, `SmokeTests/Program.cs`, `.github/workflows/verify.yml`.

The domain test harness exercises compatibility rules, power boundaries, filtering, price overrides, persistence, validation and budget suggestions. The Windows WPF smoke test opens the window and checks selections, slider/filter behavior, repeated generation and reset. The workflow also builds and publishes the EXE and checks that its window starts.

To run the tests from source:

```powershell
dotnet run --project Tests/PCBuilder.Tests.csproj
dotnet run --project SmokeTests/PCBuilder.SmokeTests.csproj
```

The WPF test needs Windows. Automated tests do not replace a manual visual check, file-dialog walkthrough, projector/DPI check or verification of real hardware specifications. See `TEST_REPORT.md` for the test matrix and `PRESENTATION.md` for a suggested demonstration.

---

## 3. 25 short viva questions and answers

1. **What is the project?** An offline PC builder and compatibility checker for Windows.
2. **What problem does it solve?** It helps users plan parts, check defined compatibility rules and estimate costs.
3. **Which language is used?** C# 12.
4. **Which framework is used?** .NET 8 with WPF.
5. **What is WPF?** A Windows framework for building desktop user interfaces.
6. **What is XAML?** A declarative language used here to define the interface.
7. **What is MVVM?** Model–View–ViewModel, a pattern separating data, UI and UI state.
8. **What is the base hardware class?** `HardwareComponent`.
9. **Why is the base class abstract?** It defines common behavior while specific hardware types implement it.
10. **What is inheritance here?** CPU, GPU and other component classes derive from `HardwareComponent`.
11. **Where is polymorphism used?** Each hardware type provides its own `GetSummary()` implementation.
12. **What does `PCBuild` store?** Up to eight selected hardware components.
13. **How is the total calculated?** It sums the effective price of each selected part.
14. **What is the effective price?** The custom price when entered; otherwise the catalog price.
15. **What does `??` mean?** It supplies a fallback when the value on its left is `null`.
16. **What does `EvaluateBuild()` do?** It checks the rules and returns the status and messages.
17. **How many compatibility rules are there?** Ten, R-01 through R-10.
18. **What is the power formula?** CPU TDP + GPU TDP + 60 W, when a CPU or GPU is selected.
19. **Why is PSU headroom added?** To recommend capacity above the estimated load; the app uses 30%.
20. **How does the budget builder work?** It samples compatible builds and selects the closest sampled price.
21. **Does it guarantee the best build?** No; it does not exhaustively search or benchmark performance.
22. **What is LINQ used for?** Filtering, sorting and summing data in memory.
23. **What format stores builds?** JSON.
24. **What does `INotifyPropertyChanged` do?** It tells WPF when bound properties change.
25. **Are all real-world compatibility issues checked?** No; only the implemented rules are checked, so specifications must be verified.
