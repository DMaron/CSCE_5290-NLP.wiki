# Lab 1
## Coding Exercise

Code is saved to GitHub repository:

`# Import libraries

import urllib.request

from bs4 import BeautifulSoup

import nltk

from nltk.corpus import stopwords

# Download stopwords
nltk.download("stopwords")

# Read SpaceX Wikipedia page
response = urllib.request.urlopen("https://en.wikipedia.org/wiki/SpaceX")
html = response.read()

# Apply BeautifulSoup
soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)

# Count tokens
tokens = [t for t in text.split()]
freq = nltk.FreqDist(tokens)

# Plot graph WITHOUT removing the stopwords
freq.plot(10, cumulative="False")

# Remove stopwords
clean_tokens = tokens[:]

sr = stopwords.words("english")

for token in tokens:
  if token in stopwords.words("english"):
    clean_tokens.remove(token)

freq = nltk.FreqDist(clean_tokens)

# Print graph after removing stopwords
freq.plot(10, cumulative='False')
`

### Output image: ![Top 10 words](https://github.com/DMaron/CSCE_5290-NLP/blob/main/Screen%20Shot%202021-09-02%20at%205.14.29%20PM.png)


Questions:
1.	Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.
2.	Based on high frequency words what information you can extract from the graph?
3.	Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?
