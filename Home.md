## How to test

I test the scrapers using a script similar to the following:
```python
import uoftscrapers
import logging
import sys

logger = logging.getLogger("uoftscrapers")
logger.setLevel(logging.INFO)
ch = logging.StreamHandler(sys.stdout)
ch.setLevel(logging.INFO)
logger.addHandler(ch)

uoftscrapers.ScraperName.scrape(location='./data')
```