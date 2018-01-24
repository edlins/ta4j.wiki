## What is XLS Testing?

XLS testing is a method of creating JUnit test cases for indicators and criteria.  XLS testing reads an XLS spreadsheet of bar data columns (date, open, high, low, close, and volume) and formula columns (intermediate calculations and final calculations) and uses the final calculations as the expected results in a JUnit test case.  As a special case, a criterion spreadsheet also has a column representing an arbitrary trading record (see Criteria below).  The ta4j indicator or criterion uses the same bar data to calculate the actual results.  Then, in standard JUnit style, the actual results are compared to the expected results.

## Why XLS Testing?

A contributor who develops a new indicator might be tempted to write a unit test with an obviously wrong expected value of -1000.0, run the unit test which fails, then copy the actual value from the JUnit output into the unit test as the expected value.  This is circular logic as the expected value is defined as the actual value of the indicator.  A JUnit test case written in this manner might appear like
```
RSIIndicator rsi = new RSIIndicator(new ClosePriceIndicator(data), 14); // the ta4j indicator
assertDecimalEquals(rsi.getValue(15), 62.7451);                         // actual value compared to expected "magic number"
```
There is no indication of how 62.7451 was calculated as the expected value.  One would have to copy the data and perform the RSI calculation on paper or in a spreadsheet in order to validate this "magic value" as correct or incorrect.  This is problematic when the initial implementation of the indicator is flawed, as the flawed result is used as the expected result, which obviously matches the actual result.  So, the test passes when the implementation is incorrect.

XLS testing forces the contributor to provide an alternate implementation of their calculations in an XLS spreadsheet that may be inspected and validated.  It allows the contributor to "show their work" in a way that may be confirmed.

## Indicator Spreadsheet

An example of an XLS RSI indicator spreadsheet might be

|   | A | B | C | D | E | F | G | H | I | J | K |
|---|---|---|---|---|---|---|---|---|---|---|---|
|1| GOLD weekly prices |
|2|
|3| Param | Value |
|4| length | 13 |
|5|
|...|
|15| Date       | Open   | High  | Low   | Close | Volume    | Gain | AvgGain | Loss | AvgLoss | RSI    |
|16| 5/01/1979  | 229.35 | 229.7 | 219.5 | 224.8 | 121888889 | 0    | 0       | 0    | 0       | 0      |
|17| 12/01/1979 | 225.7  | 228   | 217.5 | 219.4 | 150522222 | 0    | 0       | 5.4  | 0.415   | 0      |
|18| 19/01/1979 | 220.15 | 237.5 | 216.6 | 237   | 152477778 | 17.6 | 1.353   | 0    | 0.383   | 77.929 |
|...|

Rows 6 - 14 are blank and not shown here, and values are show only to three decimal places for brevity.  In this example, the two sections are visible: the parameters section and three rows of the data section.  Each is preceded by its corresponding section header.

### Parameters Section

The parameters section header has "Param" in it's first cell and signals the start of the indicator parameters.  Each parameter row has a name and a value.  The name is only informational for self-documentation.  The value is referenced in the formulas in the calculation columns of the data section.  In this example, there is only one parameter named length with value 13 in cell $B$4.  This cell reference should be used in the formulas.  When this value is changed, the calculated values should change.  Other indicators may have additional parameters that would appear in subsequent rows.

### Data Section

The data section header has "Date" in it's first cell and signals the start of the indicator data and calculations.  In this example, three bars of data are shown (Jan 5, Jan 12, and Jan 19).  After the Volume column, the calculation columns begin.  These columns contains formulas but the formula results are shown above.  There are four intermediate value columns (Gain, AvgGain, Loss, AvgLoss) and a final column (RSI).  It might have been even more clear if another intermediate value column for RS (relative strength) had been added and that value used in the final RSI column!

Regardless, it's not hard to validate each intermediate calculation as well as the final calculation either by recalculating by hand, or by examining the column formulas, or both.  Logic flaws may be exposed in a way that is more apparent than in the ta4j Java implementation.

## Indicator Test Class

In standard JUnit style, to build XLS indicator unit tests an indicator test class must be developed.  One such class appears like
```
public class RSIIndicatorTest extends IndicatorTest<Indicator<Decimal>, Decimal> {

    private ExternalIndicatorTest xls;

    public RSIIndicatorTest() {
        super((data, params) -> new RSIIndicator(data, (int) params[0]));
        xls = new XLSIndicatorTest(this.getClass(), "RSI.xls", 10);
    }
```

### IndicatorTest

An XLS indicator test class must extend (or contain) the IndicatorTest class, which provides standard methods for generating ta4j indicators.  The test class constructor calls the IndicatorTest constructor with the indicator's factory lambda function.  This allows for standard construction of the ta4j indicator via IndicatorTest#getIndicator(data, params) within the unit tests.  Note that this indicator is built from Indicator<Decimal> data because that is how the RSIIndicator class is written.  Some indicators are built from TimeSeries data (ATR) so in those cases the **extends** clause must be modified to
```
public class ATRIndicatorTest extends IndicatorTest<TimeSeries, Decimal>
```

### ExternalIndicatorTest

The XLS indicator test class also contains an ExternalIndicatorTest object, which provides standard methods for extracting data and calculating indicators from an external calculator.  The test class constructor initializes this object to an XLSIndicatorTest object with the test class (to get the path to the file resources), XLS file name, and a column number.  The zero-based column number indicates which column in the XLS file contains the final indicator calculation values.  In this case the column number is 10 where 0 is A, so it's column K in our example above which contains the "RSI" final calculation values.

### Indicator XLS Unit Tests

Now that these objects are initialized, standardized unit tests may be created and executed like
```
    @Test
    public void xlsTest() throws Exception {
        Indicator<Decimal> xlsClose = new ClosePriceIndicator(xls.getSeries());
        Indicator<Decimal> indicator;

        indicator = getIndicator(xlsClose, 1);
        assertIndicatorEquals(xls.getIndicator(1), indicator);
        assertEquals(100.0, indicator.getValue(indicator.getTimeSeries().getEndIndex()).doubleValue(), TATestsUtils.TA_OFFSET);
```
xls.getSeries() extracts the TimeSeries data from the XLS spreadsheet file.  This TimeSeries, along with indicator parameters, is passed to IndicatorTest#getIndicator() which returns the new Indicator<Decimal> as the actual indicator.

xls.getIndicator(params) modifies the parameters in the XLS spreadsheet file (in memory, not on disk!), re-calculates everything, and returns the new Indicator<Decimal> from the spreadsheet as the expected indicator.  Note that there must be the same number of rows (or more) in the parameters section of the XLS file as there are parameters in the params list.  In this example, params can contain up to 11 parameters.  The twelfth parameter will overwrite cell B15 which breaks the data section header!  If this example sheet is copied, the 11 rows of the parameter section should be adequate for just about any conceivable indicator.  If not, just add more rows to the parameter section, bumping down the data section.

assertIndicatorEquals(expected, actual) simply compares two indicators to ensure that they are the same size and all of their values are the same.

For good measure, a single "magic value" is also included as a fail-safe catch against accidental comparison of an indicator to itself or other misconstructed test case or class.

## Criterion Spreadsheet

### Trading Record

## Criterion Test Class

### CriterionTest

### ExternalCriterionTest

### Criterion XLS Unit Tests

## Copy-Paste-Edit

While all of this may seem complex, examples have been provided to facilitate copy-paste-edit development of indicator and criterion test classes and unit tests.  This workflow involves
1) Copy candidate test class
   - Copy from a class that uses the same data type (like ATR TimeSeries vs RSI Indicator)
2) Edit the two constructor calls within the test class constructor
   - Fix the super() call to the correct ta4j indicator class, and fix the mapping from Object... params to the indicator's actual parameters
   - Fix the XLSIndicatorTest() constructor call to the correct XLS file name and indicator column number
3) Modify the getIndicator() calls to the parameters to test, and add in a few "magic number" checks