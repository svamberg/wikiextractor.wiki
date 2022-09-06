```
ipfswich@ATLAS:~/QmbYaUpSkbXRX4K1Khid2MZjBy7C8UcX3m9BGXeHGfCUZW$ ./wikiextractor/WikiExtractor.py -o - -xns 0,2,14,100,102,104,106,108,110,112,114,116 --links --all_links -b 200M --html --redirect_insert --keep_tables -q enwiki-20220720-pages-articles-multistream.xml > wiki.data 
ERROR: Processing page: 290 A
Traceback (most recent call last):
  File "./wikiextractor/WikiExtractor.py", line 2951, in extract_process
    e.extract(out)
  File "./wikiextractor/WikiExtractor.py", line 615, in extract
    text = compact(self.clean(text))
  File "./wikiextractor/WikiExtractor.py", line 2554, in compact
    page.append(listItem[n] % line)
KeyError: u' '
ERROR: Processing page: 1433 Aare
Traceback (most recent call last):
  File "./wikiextractor/WikiExtractor.py", line 2951, in extract_process
    e.extract(out)
  File "./wikiextractor/WikiExtractor.py", line 615, in extract
    text = compact(self.clean(text))
  File "./wikiextractor/WikiExtractor.py", line 2554, in compact
    page.append(listItem[n] % line)
KeyError: u'&'
ERROR: Processing page: 1595 Alexander I of Serbia
Traceback (most recent call last):
  File "./wikiextractor/WikiExtractor.py", line 2951, in extract_process
    e.extract(out)
  File "./wikiextractor/WikiExtractor.py", line 615, in extract
    text = compact(self.clean(text))
  File "./wikiextractor/WikiExtractor.py", line 2554, in compact
    page.append(listItem[n] % line)
KeyError: u' '
```

## can you tell me why this didn't work?