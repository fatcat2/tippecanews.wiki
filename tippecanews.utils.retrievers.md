# Table of Contents

* [tippecanews.utils.retrievers](#tippecanews.utils.retrievers)
  * [directory\_search](#tippecanews.utils.retrievers.directory_search)
  * [get\_pngs](#tippecanews.utils.retrievers.get_pngs)
  * [send\_slack](#tippecanews.utils.retrievers.send_slack)
  * [get\_bylines](#tippecanews.utils.retrievers.get_bylines)
  * [get\_quote](#tippecanews.utils.retrievers.get_quote)

<a name="tippecanews.utils.retrievers"></a>
# tippecanews.utils.retrievers

<a name="tippecanews.utils.retrievers.directory_search"></a>
#### directory\_search

```python
directory_search(searchName: str) -> Dict[str, Any]
```

Helper function to search names in the Purdue Directory

**Arguments**:

- `searchName` _str_ - the name to be queried in the Purdue Directory.
  

**Returns**:

  A Dict in Slack format.

<a name="tippecanews.utils.retrievers.get_pngs"></a>
#### get\_pngs

```python
get_pngs() -> List[List[str]]
```

Retrieves a list of three-wide arrays from the Purdue PNG website.

**Returns**:

  A list of rows representing information about PNGs.

<a name="tippecanews.utils.retrievers.send_slack"></a>
#### send\_slack

```python
send_slack(title: str, link: str, date: str, is_pr: bool = False) -> None
```

A helper function that sends messages to a specified Slack channel.

**Arguments**:

- `title` _str_ - A string representing the title of the message.
- `link` _str_ - A string representing a possible link to attach with the message
- `date` _str_ - When the press release was released.
- `is_pr` _bool_ - A boolean representing whether the incoming Slack message
  is a press release or otherswise.
  

**Returns**:

  None

<a name="tippecanews.utils.retrievers.get_bylines"></a>
#### get\_bylines

```python
get_bylines(query: str) -> List[Dict[str, Any]]
```

Helper function to retrieve reporter bylines for the current payperiod.

**Returns**:

  List[Dict[str, Any]]
  A list of Slack blocks containing reporter information.

<a name="tippecanews.utils.retrievers.get_quote"></a>
#### get\_quote

```python
get_quote() -> Dict[str, Any]
```

Helper function to get and process daily quotes.

