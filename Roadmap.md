Improvements that have to be implemented:

| Description                                                  | Priority        |
|--------------------------------------------------------------|:---------------|
| <ol><li> [ ] Add possibility of **choosing the underlying data type of Bars** (Decimal, Double, Integer) (performance vs. precision)</li> -> **Extract Decimal interface**. **Write Decimal, Double and Integer implementations** <br/> -> Find a way to enable to choose between those implementations<br/>Existing Prototype: [link](https://github.com/ta4j/ta4j/tree/Prototype/Decimal-Interface-And_Columnar-TimeSeries/ta4j-core/src/main/java/org/ta4j/core/prototype)| ++++++
| <ol><li> [ ] Improve caching system. Find a way to let the last Bar uncached.</li> | +++++
| <ol><li> [ ] Add indicator registering system to trading record (stop-loss, stop-gain)</li> | +++
| <ol><li> [ ] Add **more indicators** <li> MVWAP: http://www.investopedia.com/articles/trading/11/trading-with-vwap-mvwap.asp</li><li> HPI: http://www.metastock.com/customer/resources/taaz/?c=3&p=61</li><li> Zigzag: http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:zigzag</li><li> Some of this list: http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators</li>| ++
| <ol><li> [ ] [Deploy snapshot automatically](http://xeiam.com/configure-travis-ci-to-deploy-snapshots/)</li></ol> | +
| <ol><li> [ ] Indicators viewer example</li> | +
| <ol><li> [ ] Decimal performance improvements</li>  (see Add possibility of choosing the underlying data type of Bars)| +++++
| <ol><li> [ ] Clean mock objects</li> | +
