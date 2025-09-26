# NinjaTrader 8 Custom Development Guide

## Project Overview
This is a NinjaTrader 8 custom scripting repository for developing trading indicators, strategies, and other NinjaScript components.

## Environment Details
- **Language**: C# 13.0
- **Target Framework**: .NET Framework 4.8
- **Platform**: Windows x64
- **IDE**: Visual Studio 2022
- **Build System**: MSBuild/dotnet CLI
- **UI Framework**: WPF (Windows Presentation Foundation)

## Project Structure

```
Custom/
├── Indicators/           # Technical indicators (RSI, MACD, SMA, etc.)
├── Strategies/          # Trading strategies and algorithms
├── BarsTypes/           # Custom bar types (Range, Renko, etc.)
├── DrawingTools/        # Chart drawing tools
├── MarketAnalyzerColumns/ # Custom market scanner columns
├── OptimizationFitnesses/ # Strategy optimization metrics
├── ChartStyles/         # Custom chart rendering styles
├── ShareServices/       # Integration with external services
├── SuperDomColumns/     # SuperDOM column customizations
└── PerformanceMetrics/  # Custom performance metrics

```

## Key Dependencies
- `NinjaTrader.Core.dll` - Core trading functionality
- `NinjaTrader.Gui.dll` - GUI components
- `SharpDX.dll` - DirectX graphics for chart rendering
- `NinjaTrader.Vendor.dll` - Third-party integrations

## Development Guidelines

### Creating Indicators

Indicators inherit from the `Indicator` base class and implement calculation logic:

```csharp
namespace NinjaTrader.NinjaScript.Indicators
{
    public class MyIndicator : Indicator
    {
        protected override void OnStateChange()
        {
            if (State == State.SetDefaults)
            {
                Name = "My Indicator";
                IsOverlay = true;  // true if drawn on price panel
                AddPlot(Brushes.Blue, "MyPlot");
            }
        }

        protected override void OnBarUpdate()
        {
            // Calculation logic
            Value[0] = Close[0] * 1.01;  // Example calculation
        }
    }
}
```

#### Key Methods for Indicators:
- `OnStateChange()` - Configure properties, plots, and lines
- `OnBarUpdate()` - Main calculation logic per bar
- `OnMarketData()` - Handle real-time market data
- `AddPlot()` - Add visual plots
- `AddLine()` - Add horizontal reference lines

### Creating Trading Strategies

Strategies inherit from the `Strategy` base class:

```csharp
namespace NinjaTrader.NinjaScript.Strategies
{
    public class MyStrategy : Strategy
    {
        protected override void OnStateChange()
        {
            if (State == State.SetDefaults)
            {
                Name = "My Strategy";
                EntriesPerDirection = 1;
                EntryHandling = EntryHandling.AllEntries;
            }
        }

        protected override void OnBarUpdate()
        {
            // Trading logic
            if (CrossAbove(SMA(10), SMA(20), 1))
                EnterLong();
            else if (CrossBelow(SMA(10), SMA(20), 1))
                EnterShort();
        }
    }
}
```

#### Key Methods for Strategies:
- `EnterLong()`, `EnterShort()` - Enter positions
- `ExitLong()`, `ExitShort()` - Exit positions
- `SetStopLoss()`, `SetProfitTarget()` - Risk management
- `OnOrderUpdate()` - Monitor order status
- `OnExecutionUpdate()` - Handle trade executions

### Accessing Market Data

```csharp
// Price data (0 = current bar, 1 = previous bar)
Close[0]   // Close price
Open[0]    // Open price
High[0]    // High price
Low[0]     // Low price
Volume[0]  // Volume
Time[0]    // Bar timestamp

// Built-in indicators
SMA(20)[0]           // Simple Moving Average
EMA(10)[0]           // Exponential Moving Average
RSI(14, 3)[0]        // RSI
MACD(12, 26, 9)      // MACD object
ATR(14)[0]           // Average True Range

// Crossover detection
CrossAbove(series1, series2, barsAgo)
CrossBelow(series1, series2, barsAgo)
```

### State Management

The `OnStateChange()` method handles lifecycle events:

```csharp
protected override void OnStateChange()
{
    switch (State)
    {
        case State.SetDefaults:
            // Set default properties
            break;
        case State.Configure:
            // Add data series
            break;
        case State.DataLoaded:
            // Initialize indicators
            break;
        case State.Terminated:
            // Cleanup resources
            break;
    }
}
```

## Build Commands

```bash
# Build the project
dotnet build NinjaTrader.Custom.csproj -c Release

# Clean build artifacts
rm -rf obj bin/Release bin/Debug

# Note: The project may have build issues with duplicate assembly
# attributes in obj folder. Clean obj folder if build fails.
```

## Important Properties

### Indicator Properties
- `IsOverlay` - Draw on price panel (true) or separate panel (false)
- `IsSuspendedWhileInactive` - Suspend calculations when not visible
- `Calculate` - OnBarClose, OnEachTick, or OnPriceChange
- `DisplayInDataBox` - Show values in data box
- `DrawOnPricePanel` - Force drawing on price panel

### Strategy Properties
- `EntriesPerDirection` - Max entries in one direction
- `EntryHandling` - How to handle entry orders
- `ExitOnSessionCloseSeconds` - Auto-exit before session close
- `IsExitOnSessionCloseStrategy` - Enable session close handling
- `BarsRequiredToTrade` - Minimum bars before trading

## Best Practices

1. **Error Handling**: Always use try-catch blocks in production code
2. **Performance**: Cache frequently used values to avoid recalculation
3. **Debugging**: Use `Print()` to output debug info to NinjaTrader Output window
4. **State Management**: Properly handle all state transitions
5. **Resource Cleanup**: Dispose of resources in State.Terminated
6. **Naming Convention**: Prefix system indicators with @ symbol
7. **Thread Safety**: OnBarUpdate runs on separate thread - be careful with UI updates

## Common Patterns

### Multi-Timeframe Analysis
```csharp
protected override void OnStateChange()
{
    if (State == State.Configure)
    {
        AddDataSeries(BarsPeriodType.Minute, 5);  // Add 5-min data
        AddDataSeries(BarsPeriodType.Minute, 60); // Add 60-min data
    }
}

protected override void OnBarUpdate()
{
    if (BarsInProgress == 0) // Primary series
    {
        // Main logic
    }
    else if (BarsInProgress == 1) // 5-min series
    {
        // 5-min logic
    }
}
```

### Position Management
```csharp
// Check position status
if (Position.MarketPosition == MarketPosition.Flat)
{
    // No position
}
else if (Position.MarketPosition == MarketPosition.Long)
{
    // In long position
    double unrealizedPnL = Position.GetUnrealizedProfitLoss(PerformanceUnit.Currency);
}
```

## Debugging Tips

1. Enable NinjaScript Output window: New > NinjaScript Output
2. Use Print() statements liberally during development
3. Check Log tab for compilation errors
4. Use Visual Studio debugger by attaching to NinjaTrader process
5. Enable trace orders in strategy settings for order debugging

## External Resources

- **Official Documentation**: https://ninjatrader.com/support/helpguides/nt8/
- **Developer Portal**: https://developer.ninjatrader.com/
- **Support Forum**: https://ninjatrader.com/support/forum/
- **API Best Practices**: https://ninjatrader.com/support/helpguides/nt8/ninjascript_best_practices.htm

## Notes

- All custom scripts must be in the `NinjaTrader.NinjaScript` namespace
- The `@` prefix in filenames indicates system/default scripts
- Compilation happens automatically when saving in NinjaScript Editor
- External DLL references should be added to NinjaTrader.Custom.csproj
- Resource files handle multi-language support for UI strings