Welcome to the fletcher wiki!

We mainly use this space to collect links to related projects, e.g. upstream issues that we would like to see fixed in general.

## Apache Arrow issues

* ~[Add to_pandas to ChunkedArray](https://issues.apache.org/jira/browse/ARROW-2662)~ `0.10.0`
* ~[Make dictionary_encode and unique accesible on Column / ChunkedArray](https://issues.apache.org/jira/browse/ARROW-2663)~ `0.10.0`
* ~[Implement __getitem__ / slicing on Buffer](https://issues.apache.org/jira/browse/ARROW-2664)~ `0.10.0`
* [Add index() method to find first occurence of Python scalar](https://issues.apache.org/jira/browse/ARROW-2665)
* ~[numpy.asarray should trigger to_pandas on Array/ChunkedArray](https://issues.apache.org/jira/browse/ARROW-2666)~ `0.10.0`
* ~[[C++] Implement take kernel functions](https://issues.apache.org/jira/browse/ARROW-772)~ `0.16.0`
* ~[Add pandas-like take method to Array/Column/ChunkedArray](https://issues.apache.org/jira/browse/ARROW-2667)~ `0.14.0`
* ~[Add nicer __repr__ for Column / ChunkedArray](https://issues.apache.org/jira/browse/ARROW-889)~ `0.10.0`
* [Variable step size slicing for arrays](https://issues.apache.org/jira/browse/ARROW-2714)
* ~[pa.array from np.datetime[D] and type=pa.date64 produces invalid results](https://issues.apache.org/jira/browse/ARROW-2741)~ `0.10.0`
* ~[Inconsistent handling of np.nan](https://issues.apache.org/jira/browse/ARROW-2806)~ `0.10.0`
* ~[Casting float NaN to int should raise an error on safe cast](https://issues.apache.org/jira/browse/ARROW-2854)~ `0.11.0`
* [[Python] Implement to_numpy on ChunkedArray](https://issues.apache.org/jira/browse/ARROW-8350)

## Pandas issues

* ~[Series[EA].astype always casts intermediate to NumPy array](https://github.com/pandas-dev/pandas/issues/21296)~ `0.24.0`
* [Direct delegation of Series methods to ExtensionArrays](https://github.com/pandas-dev/pandas/issues/21305)
* [pd.concat of Series with int64 column and Serias with int64-ExtensionArray yields int64](https://github.com/pandas-dev/pandas/issues/21792)
* ~[Accept constant memoryviews in HashTable.lookup](https://github.com/pandas-dev/pandas/pull/21688)~ `0.24.0`
* ~[_reduce needs to be defined on non-NumPy ExtensionArrays](https://github.com/pandas-dev/pandas/issues/21920) / [add reduce op (and groupby reduce) support to EA](https://github.com/pandas-dev/pandas/issues/21789)~ `0.24.0`
* ~[BUG: pandas.core.ops.dispatch_to_extension_op fails with UnboundLocalError](https://github.com/pandas-dev/pandas/issues/22414)~ `0.24.0`
* [BUG: ExtensionArray formatting of datetime-like forces nanosecond precision](https://github.com/pandas-dev/pandas/issues/33319)
* [BUG: concat_{categorical, compat} leads to erroneous result on non-ns datetime-EA](https://github.com/pandas-dev/pandas/issues/33331)