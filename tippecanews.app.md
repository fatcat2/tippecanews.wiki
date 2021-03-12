# Table of Contents

* [tippecanews.app](#tippecanews.app)
  * [serve](#tippecanews.app.serve)
  * [favicon](#tippecanews.app.favicon)
  * [directory\_search\_route](#tippecanews.app.directory_search_route)
  * [byline\_route](#tippecanews.app.byline_route)
  * [cms](#tippecanews.app.cms)
  * [tcms](#tippecanews.app.tcms)
  * [email](#tippecanews.app.email)
  * [test\_me](#tippecanews.app.test_me)
  * [interactive](#tippecanews.app.interactive)
  * [newsfetch](#tippecanews.app.newsfetch)

<a name="tippecanews.app"></a>
# tippecanews.app

<a name="tippecanews.app.serve"></a>
#### serve

```python
@app.route("/")
serve()
```

Renders the instruction page.

**Returns**:

  The template for the instruction page.

<a name="tippecanews.app.favicon"></a>
#### favicon

```python
@app.route("/favicon.ico")
favicon()
```

Returns the favicon.

**Returns**:

  The favicon file

<a name="tippecanews.app.directory_search_route"></a>
#### directory\_search\_route

```python
@app.route("/directory", methods=["POST"])
directory_search_route()
```

Takes in a username and searches it through the Purdue Directory.

**Returns**:

  Information found by querying the Purdue Directory in JSON form.

<a name="tippecanews.app.byline_route"></a>
#### byline\_route

```python
@app.route("/bylines", methods=["POST"])
byline_route()
```

Returns the bylines in a Slack-compatible format.

**Returns**:

  Bylines in a Slack-compatible format

<a name="tippecanews.app.cms"></a>
#### cms

```python
@app.route("/cms", methods=["GET", "POST"])
cms()
```

Returns the link to CMS in a Slack-compatible format.

**Returns**:

  CMS in a Slack-compatible format

<a name="tippecanews.app.tcms"></a>
#### tcms

```python
@app.route("/tcms", methods=["GET", "POST"])
tcms()
```

Returns the TCMS link in a Slack-compatible format.

**Returns**:

  TCMS in a Slack-compatible format

<a name="tippecanews.app.email"></a>
#### email

```python
@app.route("/email", methods=["GET", "POST"])
email()
```

Returns the email link in a Slack-compatible format.

**Returns**:

  Email link in a Slack-compatible format

<a name="tippecanews.app.test_me"></a>
#### test\_me

```python
@app.route("/test")
test_me()
```

Test function to ensure things are working.

<a name="tippecanews.app.interactive"></a>
#### interactive

```python
@app.route("/interactive", methods=["POST"])
interactive()
```

A route to handle interactions with press release messages.

<a name="tippecanews.app.newsfetch"></a>
#### newsfetch

```python
@app.route("/newsfetch")
newsfetch()
```

Function that scans through various Purdue news channels in order to find information within 15 minutes of it happening.
News sources being scanned:
* PUPD logs
* Some of the RSS feeds from Purdue news

