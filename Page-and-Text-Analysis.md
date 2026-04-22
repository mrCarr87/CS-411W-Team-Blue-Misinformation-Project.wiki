Authors: (Ryan Asberry)

# How to analyze a page
## Link Analysis
At the home page of the website, you are given a search bar with the heading "Analyze a link"
<img width="1197" height="448" alt="image" src="https://github.com/user-attachments/assets/7973b086-52c4-4e97-8fe3-2f71fb3d5962" />

In the search bar, you will take a link of any given article you wish to have analyzed and paste it into the search bar, and click on "Submit". After a period of wait time, the website will respond with a summary of the analysis or an error, which will be discussed further down.

## Text Analysis
If the link doesn't work, copy the text from your desired article, then at the top of the analysis page, above the "Analyze a link" header, there is a switch. There are two options on the switch "Analyze a URL" and "Paste Text" (The default is "Analyze a URL")

<img width="221" height="46" alt="image" src="https://github.com/user-attachments/assets/8173865e-2bda-4197-86d3-2870e1687707" />

click on "Paste Text" and it will bring you to a new page
<img width="889" height="515" alt="image" src="https://github.com/user-attachments/assets/0e7a6edb-8e9e-4ab1-9d7e-63c78535eb48" />

In this, you can paste your text, then click "Analyze text". The website will report back with either analysis results or an error, which will be discussed further down.

## Understanding the results
<img width="874" height="422" alt="image" src="https://github.com/user-attachments/assets/6b6b1c21-8548-4005-b760-b4a2b3631e28" />

The image above shows an example of the results of analyzed text. It will give you 6 main datapoints to review: Score, claim vs opinion summary, fact vs speculation clarity, source citations, example claim, example opinion. The score is a numeric score between 0 and 100, with 0 being low and untrustworthy credibility, and 100 being high and trustworthy credibility. Claim vs opinion summary will give a percentage of how much the article is facts and how much is opinion. The fact vs speculation gives an indicator if the factuality of the article is clear or if speculation is the predominant factor in the overall article. Source Citations will give a list of sources cited in the article (great for research papers and online encyclopedias). Example claim and Example opinion will give quoted examples of either a claim made by the author in the article or a quoted opinion. This is all packed together into an easy-to-read format that allows users to better understand what is in the article and what you can look for to understand what you want to extract from the article

# Common Errors
## Error: Invalid Token
This is an error received if the website cannot send an API call to the AI background. This can be resolved by re-logging into the website or reloading. If these fixes do not work, simply wait and try again at another point.

## Error: Article Extraction Failed
This error is thrown usually if the article is behind a paywall or some kind of subscription lock. If possible, copy the text of the article and use the Paste Text tab instead of the URL.
