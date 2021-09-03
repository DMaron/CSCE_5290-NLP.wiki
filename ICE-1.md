# Lab 1
## Coding Exercise

Code is saved to GitHub repository:

`
import urllib.request

from bs4 import BeautifulSoup

import nltk

from nltk.corpus import stopwords

nltk.download("stopwords")

response = urllib.request.urlopen("https://en.wikipedia.org/wiki/SpaceX")

html = response.read()

soup = BeautifulSoup(html,"html5lib")

text = soup.get_text(strip=True)

tokens = [t for t in text.split()]

freq = nltk.FreqDist(tokens)

freq.plot(10, cumulative="False") # Plot graph WITHOUT removing the stopwords

clean_tokens = tokens[:]

sr = stopwords.words("english")

for token in tokens:

   if token in stopwords.words("english"):

     clean_tokens.remove(token)

freq = nltk.FreqDist(clean_tokens)

freq.plot(10, cumulative='False') # Print graph after removing stopwords

frequency = []

for key,val in freq.items():
  frequency.append(val) 

import matplotlib.pyplot as plt

plt.hist(frequency, bins=5)

plt.show()
`

### Output image: 

![Top 10 words](https://github.com/DMaron/CSCE_5290-NLP/blob/main/Screen%20Shot%202021-09-02%20at%205.14.29%20PM.png)


## Questions:
1.	Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.
**Answer**: _We use stopwords to create concordance among the central words in a sentence. They usually do not have specific meaning and do not add to the overall context, therefore they do not need to be counted in an NLP frequency distribution. The fact that they appear repeatedly in a text is another reson to remove them from the distribution, since they distort the results._

2.	Based on high frequency words what information you can extract from the graph?
**Answer**: _The 10 most frequent words indicate that the text is about SpaceX rocket launches that are retrived from space._
 
3.	Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?
**Answer**: _Yes, a histogram is another form to visualize a frequency distribution. I have added a histogram at the end of my code. It shows that the vast majority of the words occur less than 30 times in the text._

## Histogram image:

![Histogram image](https://github.com/DMaron/CSCE_5290-NLP/blob/bbf42bd6d55e453f28fae578f5536610895ebe78/Screen%20Shot%202021-09-02%20at%2010.13.17%20PM.png)
