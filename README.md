# How to Read HTML Tables with Pandas

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=Pandas&color=brightgreen" />](https://github.com/topics/pandas) [<img src="https://img.shields.io/static/v1?label=&message=Python&color=important" />](https://github.com/topics/python)

- [What does pandas.read_html() do?](#what-does-pandasread_html-do)
- [Getting Started](#getting-started)
- [Cleanup and processing of HTML table data](#cleanup-and-processing-of-html-table-data)
- [Invalid and imperfect HTML](#invalid-and-imperfect-html)
- [Extracting HTML tables from files](#extracting-html-tables-from-files)
- [Extracting HTML tables from URLs](#extracting-html-tables-from-urls)
- [Analyzing and visualizing scraped data](#analyzing-and-visualizing-scraped-data)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

[Pandas](https://pandas.pydata.org/) is one of the most popular Python libraries for data analysis. This library has many useful functions. One of such functions is pandas `read_html`. It can convert HTML tables into pandas DataFrame efficiently. 

This tutorial will show you how useful pandas `read_html` can be, especially when combined with other helpful functions.

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/pandas-read-html-tables?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877).

## What does pandas.read_html() do?

`pandas.read_html()` searches a page for `<table>` elements and returns **a list of DataFrames**,
one per table it finds — not a single frame. That detail is the source of most first-time
confusion: the call succeeds, and what comes back still needs indexing.

Under the hood pandas hands the markup to lxml, html5lib or BeautifulSoup, which is why malformed
HTML often still parses. What it does not do is run JavaScript or send custom headers, so a table
drawn in the browser after load will not be there. This guide covers reading tables from both URLs
and files with pandas, selecting the one you want, cleaning it, and plotting the result.

## Getting Started

Pandas can be installed using the `pip` command or `conda` command if you’re using Anaconda.

```shell
pip3 install pandas
conda install pandas
```

You must also install `lxml`, `html5lib`, `BeautifulSoup4`, and `Matplotlib` libraries to facilitate reading & parsing the HTML and plotting the information.

Here are the `pip` commands to install:

```shell
pip3 install lxml
pip3 install html5lib
pip3 install BeautifulSoup4
pip3 install matplotlib
```

 If you are using the `conda` prompt, use the following commands:

```shell
conda install lxml
conda install html5lib
conda install BeautifulSoup4
conda install matplotlib
```

In the following line of the code, a variable contains HTML. You should note that we’re using Python’s triple quote conventions to store multiline strings in a variable easily.

```python
html = '''
<table>
    <thead>
        <tr>
            <th>Sequence</th>
            <th>Country</th>
            <th>Population</th>
            <th>Updated</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>China</td>
            <td>1,439,323,776</td>
            <td>1-Dec-2020</td>
        </tr>
        <tr>
            <td>2</td>
            <td>India</td>
            <td>1,380,004,385</td>
            <td>1-Dec-2020</td>
        </tr>
        <tr>
            <td>3</td>
            <td>United States</td>
            <td>331,002,651</td>
            <td>1-Dec-2020</td>
        </tr>
    </tbody>
</table>'''
```

The next step is to import pandas and call the pandas `read_html` function:

```python
import pandas as pd
 
df_list = pd.read_html(html) 
```

Note that the pandas `read_html` function returns a list of Pandas `DataFrame` objects. This can be verified by checking the length of the `df_list` variable:

```python
print(len(df_list))
# OUTPUT: 1
```

Let’s check the content of the DataFrame by printing it. 

```
print(df_list[0])
```

When you run from the terminal, the data from HTML tables will be extracted and displayed as follows:

```shell
$ python3 read_html.py
   Sequence        Country  Population     Updated
0         1          China  1439323776  1-Dec-2020
1         2          India  1380004385  1-Dec-2020
2         3  United States   331002651  1-Dec-2020
```

If you’re using Jupyter Notebook, the output of the same command will have a better appearance.

![pandas DataFrame created from string](https://images.prismic.io/oxylabs-sm/MDAzMjY5ZTctMTJjMy00ZWQwLWE5YWQtMzQ5MzU0NTFhODQw_image1_df_from_string.png?auto=compress,format&rect=0,0,1392,296&w=1392&h=296&fm=webp&q=75)

## Cleanup and processing of HTML table data

The index column can be easily updated by calling the `set_index()` function of the DataFrame:

```
population = df_list[0].set_index('Sequence')
```

Once again, let’s take a look at the output from the Jupyter Notebook of this new DataFrame.

![pandas DataFrame after updating index column](https://images.prismic.io/oxylabs-sm/N2RkYjY1ZDAtMjBiNS00NTBjLWE5YjctNDg5Y2VmOWIyMThm_image2_fixed_index_column.png?auto=compress,format&rect=0,0,1392,351&w=1392&h=351&fm=webp&q=75)

The data types can be checked by calling `info()` function of the DataFrame as follows:

```python
population.info()
```

The output will be as follows:

```shell
<class 'pandas.core.frame.DataFrame'>
Int64Index: 3 entries, 1 to 3
Data columns (total 3 columns):
 #   Column      Non-Null Count  Dtype 
---  ------      --------------  ----- 
 0   Country     3 non-null      object
 1   Population  3 non-null      int64 
 2   Updated     3 non-null      object
dtypes: int64(1), object(2)
```

Note the `Dtype` for the column `Updated` is `object`. It means that pandas `read_html` function didn’t understand that this column is date. 

There are multiple ways to do this. The easiest of these methods is to use one more parameter of the pandas `read_html` function. This parameter is `parse_dates`:

```python
pd.read_html(html, parse_dates=[3])
# OR
pd.read_html(html, parse_dates=['Updated'])
```

This time, if the `.info()` function is called, the DataFrame will have correct data types:

![DataFrame with date-time data type](https://images.prismic.io/oxylabs-sm/OWFlMDIxNmYtMzRlYy00M2YyLWI5YzAtOTk4MjJlZTUyYTBl_image3_fixed_dates.png?auto=compress,format&rect=0,0,1390,715&w=1390&h=715&fm=webp&q=75)

## Invalid and imperfect HTML

The HTML that we used in the previous example is valid. If the heading in the HTML table is embedded in regular `<tr>` and `<td>` tags, the DataFrame will be created with default numeric columns.

![Column's headings as rows](https://images.prismic.io/oxylabs-sm/Y2FhNTNkMWQtMTJkYy00NWU4LTkwMGEtYTdiZjcwYmM2YmNm_image6_invalid_html.png?auto=compress,format&rect=0,0,1386,327&w=1386&h=327&fm=webp&q=75)

In such cases, you can use another optional parameter of pandas `read_html` method as follows:

```python
pd.read_html(html_no_head,header=0)
```

## Extracting HTML tables from files

Extracting data from HTML tables that are in HTML files is almost the same as reading from strings.

Instead of the HTML string, the pandas `read_html` needs the file path, relative or absolute. Assuming that the **population.html** file contains the HTML table with population information which is currently located in the **tmp** folder, we can read the HTML table as follows:

```
population_file= pd.read_html("/tmp/population.html",parse_dates=['Updated'],index_col=0)
population_file[0]
```

![HTML file converted to DataFrame](https://images.prismic.io/oxylabs-sm/OTNjOGZjNWYtMDg2OS00NjdhLTllYTEtZTE1OTQyODYwMGZi_image5_reading_files.png?auto=compress,format&rect=0,0,1373,309&w=1373&h=309&fm=webp&q=75)

## Extracting HTML tables from URLs

Pandas can directly connect to web URLs and read HTML tables. This functionality can be used for further [Python web scraping](https://oxylabs.io/blog/python-web-scraping?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877). 

The first step is to extract the list of tables using the Pandas `read_html` function. Next, we’ll check the length of the tables returned.

```python
import pandas as pd
list_of_df = pd.read_html("https://en.wikipedia.org/w/index.php?title=Science_Fiction:_The_100_Best_Novels&oldid=1091082777")
len(list_of_df)
# OUTPUT: 7
```

To get to the exact table, there are multiple approaches possible. 

To use regular expressions, first, we need to identify any pattern inside the `<table>` that we want to scrape. Open the URL in a browser, right-click the table, and click inspect.

![HTML table markup](https://images.prismic.io/oxylabs-sm/YTU2NDg4ZDYtY2RlYS00M2I5LWI4MjMtNTU2MGRjYWY1ZjZj_image7_wikipedia.png?auto=compress,format&rect=0,0,1300,466&w=1300&h=466&fm=webp&q=75)

This regular expression can now be supplied to the optional parameter match of the pandas `read_html` function.

```python
import pandas as pd
list_of_df = pd.read_html("https://en.wikipedia.org/w/index.php?title=Science_Fiction:_The_100_Best_Novels&oldid=1091082777", match='The 100 Best Novels')
len(list_of_df)
# OUTPUT: 1
```

One more way to extract the required table is by using the specific attributes:

```python
pd.read_html("https://en.wikipedia.org/w/index.php?title=Science_Fiction:_The_100_Best_Novels&oldid=1091082777", attrs={'class':"wikitable"})
```

## Analyzing and visualizing scraped data

Let’s find the author who has written most of the books in this Top 100 list:

```python
df=list_of_df[0]
df.value_counts(subset=['Author'])
```

This will print the following pandas series:

```python
Author               
Philip K. Dick           6
J. G. Ballard            4
Robert A. Heinlein       3
Brian Aldiss             3
Thomas M. Disch          3
                        ..
```

It gives us the information that Philip K. Dick has written 6 books out of these 100 best books. If needed, you can also plot charts to represent the same information.

```python
df = df.value_counts(subset=['Author']).reset_index(name='BookCount')
```

The next step is to make a subset of this DataFrame, where authors have published 3 or more books out of these Top 100:

```python
top_df = df[df['BookCount'] >= 3]
print(top_df)
```

The output will be the following DataFrame:

```python
  Author  BookCount
0      Philip K. Dick          6
1       J. G. Ballard          4
2  Robert A. Heinlein          3
3        Brian Aldiss          3
4     Thomas M. Disch          3
```

And finally, this data can be plotted as a horizontal bar chart:

```python
top_df.plot.barh(x='Author',y='BookCount',figsize=(12,5))
```

![Authors with three or more books in Top 100 list](https://images.prismic.io/oxylabs-sm/NjRhOWRjMzctNjczOS00ZjlkLWJkOTAtODI0MGUyYWQxOWE4_image8_author_chart.png?auto=compress,format&rect=0,0,1390,532&w=1390&h=532&fm=webp&q=75)

If you wish to find out more about How to Read HTML Tables with Pandas, see our [blog post](https://oxylabs.io/blog/pandas-read-html-tables?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Reading tables from a URL | `pandas.read_html()` pointed at a page, returning a list of frames |
| Reading tables from a file | The same call against saved HTML on disk |
| Picking the right table | Indexing the returned list, and `match=` to select by content |
| Cleaning the result | Fixing headers, dropping junk columns and coercing dtypes |
| Imperfect HTML | What happens with malformed markup, and how to get a frame out of it anyway |
| Analysis and plotting | Taking the cleaned frame through to a chart |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why does `read_html()` return a list?

Because a page can hold many tables. Index it (`tables[0]`) or narrow the search with `match="some text"` to select by content rather than position.

### Why do I get `ValueError: No tables found`?

Either the page has no `<table>` element, or the table is built by JavaScript after the HTML loads. Check the page source rather than the browser's inspector — the inspector shows the rendered DOM, which is not what pandas receives.

### Which parser should I install?

`lxml` is the fastest and is tried first. `html5lib` with `beautifulsoup4` is more forgiving of broken markup. Installing both lets pandas fall back when the first one fails.

### How do I fix the header row?

Pass `header=0` when the first row is the header, or rename the columns after the fact. The [Cleanup and processing of HTML table data](#cleanup-and-processing-of-html-table-data) section works through a real example.

### Can `read_html()` fetch pages that need rendering or headers?

Not on its own — it performs a plain request with no control over headers. Fetch the page separately and pass the HTML string to `read_html()`, or use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877) to render the page and return finished HTML that pandas can parse.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877)
- [How to read HTML tables with pandas](https://oxylabs.io/blog/pandas-read-html-tables?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877) — the full write-up
- [Python web scraping](https://oxylabs.io/blog/python-web-scraping?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=pandas-read-html-tables&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
