# Scraping the Web the Naive Method
The _Naive Method_ of scraping the web is using the static tag, and static attributes (key and value pairs).

Using _BeautifulSoup4_ we can scrape the following HTML text encapsulated by the tag
```html
<div class="location"> Some text in here... </div>
```
```python
s.find('div', attrs={'class': 'location'}).text.strip()
```

Here the static tag is `'div'`, the static attribute key and value pair is `'class': 'location'`.

The advantage of the _Naive Method_ is that it is incredibly accurate.
The disadvantage of the _Naive Method_ is that it must be consistently maintained, that is, the web page HTML format may update over time.
