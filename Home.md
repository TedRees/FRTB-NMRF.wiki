Welcome to the FRTB-NMRF wiki!

# Main Objective: 
Digital app to estimate FRTB NMRF based on public and/or private data sources

# Mission Statement:
1)	To Drink Beer
2)	To create something relevant to our business clients
3)	To have fun creating stuff
4)	To learn about stuff 
5)	To drink more beer

# Background

There is a new regulation here https://www.bis.org/bcbs/publ/d352.htm

With revisions and latest info here https://www.bis.org/bcbs/publ/d436.htm

There is plenty of training and learning material here [Here](https://synechron.sharepoint.com/sites/ldnpractices/Shared Documents/Finance, Risk & Treasury Practice Hub/FRTB Items/FRTB Standardised.pdf)

FRTB general including challenges and case studies

The standardised model has already been created as a digitial accelerator 

This is part of the internal model and concerns the high capital requirements for risk factors where there is insufficient evidence of real market liquidity. Its called a risk factor eligibility test (RFET) and is described on Page 8 onwards in the above document

Currently many banks are struggling to put this information together from internal sources so we conducted a proof of concept during my time on the HSBC FRTB Project which used a public source of data used for regulatory reporting of trade data

https://rtdata.dtcc.com/gtr/

It was possible to extract data from here using a slow manual process which resulted in extract data set for rates only. 
We created a data set from 1/7/16 to 1/7/17 but nothing has been added since then

What are we trying to build?

There's a few things that need doing

1)	Possible app to scrape data on a regular basis from this site
For now we can do some manual updates to create a longer period of reasonable rates data
If we create an auto update it may be worth considering adding other product sets
Cameron wrote some code to go through the trade data and produce a summary of modellability based on pre-defined tenors
I then took this and manually converted into Risk Factor modellability which was used in HSBCs risk factor assessment. This ultimately resulted in a capital assessment

I produced some summaries like this 
 
Rule is based on 
The IMA model requirements of the January 2016 standard permit a bank to include a risk factor in an internal model if there are at least 24 “real price observations” of the value of the risk factor over the previous 12 months, with no more than a one-month gap between any two observations.

 
 
 



