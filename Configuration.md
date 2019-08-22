Monicron can be configured for any data source whose long-term records are stored on HDFS at CERN. To add a new source, one must do the following:
1. [Establish a Monicron Development Environment](https://github.com/jkguiang/tuda/wiki/Development#establishing-a-monicron-development-environment) (optional)
2. [Write a Fetching Function](#writing-a-fetching-function)
3. [Write a Set of Aggregations](#writing-a-set-of-aggregations)
4. [Write a Configuration File](#writing-a-configuration-file)
5. [Write a Pull Request](https://github.com/jkguiang/tuda/pulls)

## Writing a Fetching Function
Fetching functions must be written to a file in [/fetchers](https://github.com/jkguiang/tuda/tree/master/monit/fetchers). Here's an example:
```python
from .fetch_utils import fetch_wrapper, SPARK_SESSION as spark

@fetch_wrapper(tag="foo", cache="socal")
def fetch_foo(hdfs_path):
    """Fetcher function designed to retrieve certain files from a given HDFS path
       and return a Spark Dataframe of those files
    """  
    # Get job reports
    jobreports = spark.read.json(hdfs_path)
    # Get dataset
    df = (jobreports
            # A dummy filter
            .filter(col('data.some_col') == "some_val")
         )

    return df
```
Note that we have associated the function `fetch_foo` with the tag "foo" and the cache "socal" through the decorator `@fetch_wrapper`. This will be important later, but this essentially allows for a plugin system such that new fetchers and aggregations may be added at will for any cache and tied together by a single configuration file.

## Writing a Set of Aggregations
Aggregations must be written to a file or set of files in [/aggs](https://github.com/jkguiang/tuda/tree/master/monit/aggs). For example, for a source "foo," an aggregation would look like this:
```python
from .agg_utils import agg_wrapper

@agg_wrapper(tags=["foo"])
def some_aggregation(df):
    """Aggregation function that returns some (hopefully) useful value
    
    Parameters
    ----------
    df: pandas dataframe
    """
 
    return df.some_col.pd_agg_func()
```
It is important to note here that each aggregation function will have its results written to a `data.json` file, where its 
entry in that file will inherit its name. In this case, were the above function to be run, an entry named "some_aggregation" 
would be recorded in `data.json`.

Additionally, you may also design an aggregation that performs calculations on other aggregations. This simply needs to be 
marked as a "post_agg" as such:
```python
@agg_wrapper(tag=["foo"], post_agg=True)
def some_post_aggregation(aggs):
    """Aggregation function that aggregates previously made aggregations (i.e. values returned
       by functions where post_agg == False, which is the default configuration)
    
    Parameters
    ----------
    aggs: dictionary of aggregations
    """

    return aggs["some_aggregation"]/aggs["another_aggregation"]
```
By default, the `post_agg` keyword argument is set to `False`.

Finally, an aggregation may point to several sources. This is done by simply including more names in the list supplied to the 
`tags` keyword argument:
```python
@agg_wrapper(tags=["foo", "bar", "baz"])
```
You may have noticed that we do not specify a cache here. One is free to do that by supplying a cache name to the cache keyword in the `@agg_wrapper` decorator, but it is empty by default under the assumption that aggregations are likely to be re-used for many different caches.

## Writing a configuration file
Configuration files must be written in valid JSON format to a file in [/configs](https://github.com/jkguiang/tuda/tree/master/monit/configs):
```python
{
    "tag": "foo_blah",
    "hdfs_base": "/path/to/foo/in/hdfs",
    "hdfs_ext": "json.gz",
    "cache_name": "socal",
    "source_name": "foo",
    "namespace": "blah" # Optional, but allows for greater division of data for a single source
}
```


