# Starbucks-Customer-Segmentation
Customer segmentation for Starbucks reward program members on the basis of their reactions to offers, to further assist marketing team design marketing strategies accordingly

I watched the netflix documentary "The Social Dilemma" and got fascinated by how marketing strategies use Data Science in our era of Big Data.

I also read an article on how Starbucks is like a bank on Groww ( yeah, me proud reader of Groww and Finshots), and found it intresting how starbucks earns lot of money through intrest earned on the money deposited. Being a curious person, I decided to investigate how starbucks convinced its customers to deposit so much money with them. That's how I discovered Starbuck's reward program.

So, being a coffee lover and someone intrested in business mechanisms, I decided to take up this project. (My favourite is Caramel Latte, Thanks :)

<img width="381" height="266" alt="cup" src="https://github.com/user-attachments/assets/dbda7dee-893a-4e0f-9a9c-6da3bf5891ac" />

<img width="274" height="275" alt="starbucks" src="https://github.com/user-attachments/assets/0e9367d5-68cc-46b1-b6db-0b3696191149" />


ML Techniques used : K-Means, PCA, t-SNE, Gaussian Mixture Models, Silhouette plot, SSE/Inertia, Cluster Analysis
Project Domains : Market Segmentation, Marketing, Data Science, Cluster Analysis
Q Why segment customers ???

Ans - Well, because it is still a very difficult and computationally intensive task to target each customer in unique ways, as well as there would be lots of customers on which similar Marketing strategies and Discount offers would work well. Hence it makes intutive sense to break the customer base into clusters on the basis of how and which offers they react to and then proceed to make targeted strategies.

If I had a minute to tell u about this project -

Coffee, Business, Marketing, Data Science , Action !

Performed Data Engineering to merge the 3 datasets, performed Data Cleaning (Some enteries were errors cause their data was missing as well as age was 118 which seemed to be an error). (coe == customer offer engagement) 

<img width="663" height="215" alt="coee" src="https://github.com/user-attachments/assets/ac865a9e-cd92-4413-8bce-0196f509be51" />

Used Power Transforms to make dataset more gaussian since K-means likes rounder (isotropic) clusters.

Performed PCA ( Principal Component Analysis ) to reduce Data Dimensionality and avoid Curse of Dimensionality , and also so that redundant features would be removed and the data would be in continuous so that we don't need to bother ourselves with K-Prototype kind of algorithms ( its K-means plus K-mode for mixed (continuous plus categorical) data modelling )

<img width="659" height="301" alt="g1" src="https://github.com/user-attachments/assets/4bf68a88-b00e-471d-baba-6a4bc777836e" />

Used K-means clustering to form clusters, along with Silhouette score and SSE(Sum of Squared Errors)/Inertia to determine optimal number of clusters, and then Silhouette Plots to further analyse quality of clusters.


<img width="638" height="262" alt="g2" src="https://github.com/user-attachments/assets/2e3957a7-6bc3-43fe-a8dd-37e282e6b4e6" />


<img width="779" height="318" alt="g3" src="https://github.com/user-attachments/assets/ad865973-f6e8-432a-826b-f83fc0d409ca" />


Visualized Clusters in 2-D using t-SNE to further confirm the feasiblity of clusters.
Performed Gaussian Mixture Modelling since it is a Generative and not Discriminative classifier, also it's a soft classifier, to allow further scope for data-points on borders of clusters or customers which behave like 2 or more clusters. Also it can form "non-round" clusters better too.

<img width="808" height="330" alt="g4" src="https://github.com/user-attachments/assets/a82a2530-295f-4d2c-aaac-6ab9598292d5" />


Performed Cluster Analysis to determine properties and behaviours of clusters, understood the physical significance of the clusters in real life, and went ahead to think of how the company should make different strategies for these clusters.

<img width="500" height="175" alt="g5" src="https://github.com/user-attachments/assets/d87e405b-0365-4708-b904-a6178d8a1069" />

<img width="608" height="211" alt="g6" src="https://github.com/user-attachments/assets/2bed37df-ce68-4db5-ac18-d3110363200c" />


Studied present Starbucks site to see their presently deployed marketing strategies for a new customer. Developed Product Understanding and understanding of UI/UX for marketing used by them. 


<img width="507" height="269" alt="g7" src="https://github.com/user-attachments/assets/392c42ed-d26f-404e-8eee-6026416a733e" />


My findings

(Hereby might refer to clusters as "segments" too sometimes)
One cluster resembled people who were probably young office going people who were our regular customers, this is the customer segment which provides us the most monetary value currently. They react well to all offers, since they are regulars they already know the ins-and-outs of our schemes and hence use offers regularly. In my opinion, we can leave them as it is going, or even reduce the number of offers given to them slightly as long as they don't seem to be running away from us.
Another cluster had a lot of Rich, older members of reward program who usually react to discounts but not to BOGO's (Buy One Get One). A clear indication is that they like to drink coffee alone, and we can give them more discount offers than anything which requires them to buy more than one food item, and specifically not give them a BOGO offer.
Another customer segment was behaving in such a way that they only come to Starbucks when there is an offer (Us bhai us) , and their non-offer period spending is very low. I feel that by giving them small but regular offers on weekends, we can convert them to regular customers.
Another cluster resembled lower-income groups which did not seemed to be tempted by any type of offers. Either starbucks can introduce lower cost drinks to target these, or it can maintain its brand image and ignore these customers. Since India is a price sensitive market, to thrive in such a market it wouldn't hurt much to introduce a few "Mid-Priced" meals targetting middle class customers, and then slowly introducing combo-meals where we can sell a mid-priced and high priced item together in the name of discount.
One cluster had people who are moderate customers, with an okayish amount of spend, and I feel it is best to leave them as it is, and give them offers only when their frequency seems to have decreased.
The last cluster had no appreciable features, some of them were "ghosts" who had come only once or twice, and had very irregular patterns. Which , is a gentle remainder that all things which make sense mathematically do not have to make business sense .

https://private-user-images.githubusercontent.com/86561124/268490252-babab58e-3ec6-4c77-b3a0-4b10b0525ebc.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjAzNzMxOTcsIm5iZiI6MTc2MDM3Mjg5NywicGF0aCI6Ii84NjU2MTEyNC8yNjg0OTAyNTItYmFiYWI1OGUtM2VjNi00Yzc3LWIzYTAtNGIxMGIwNTI1ZWJjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDEzVDE2MjgxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTA2ODBjNDUwMzY0MDRjMWQyZjVkMTYwMmViMzgyYWU2MTAxMTQ1ZjkyOTk1NzdmYjJhN2MyZThmNmM1ZmMzNWMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.rZFJTSBq9UidTtdjyzdOhwqZ5FJqrasJprn4hwGarZQ

https://private-user-images.githubusercontent.com/86561124/268490255-3da84529-d62f-4831-8778-3034a2e19528.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjAzNzMxOTcsIm5iZiI6MTc2MDM3Mjg5NywicGF0aCI6Ii84NjU2MTEyNC8yNjg0OTAyNTUtM2RhODQ1MjktZDYyZi00ODMxLTg3NzgtMzAzNGEyZTE5NTI4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDEzVDE2MjgxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWI1NTljNWNkNDY1OTRjOWVhMGFlMTEyYjk5MDA3NDRkNTFhY2I2N2Q0NGE1MGVkNWIwZWE0YWM3YWE1ZDUzZTcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.HmyvCW6d8TPziYv7oDCxo-pBVcFfwt8iiqcAF3fcMCA

https://private-user-images.githubusercontent.com/86561124/268490258-1003b44f-c780-4c21-8638-bfa86266fbc6.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjAzNzMxOTcsIm5iZiI6MTc2MDM3Mjg5NywicGF0aCI6Ii84NjU2MTEyNC8yNjg0OTAyNTgtMTAwM2I0NGYtYzc4MC00YzIxLTg2MzgtYmZhODYyNjZmYmM2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDEzVDE2MjgxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWZhMmI2MTY5NjAxNjBkNmFlODQwMmIwMzYxNTQzYjE4NDA2MDAxYmY3OTkxMDg1MWRkMzFkZTdmNjU3OWU3NzUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.SvSwU34Rf6yF3p9D9jFAcdCY65986-1RhqAwxrhqarc

https://private-user-images.githubusercontent.com/86561124/268490259-ceb2eb5a-fbbc-4955-8559-ba2c7f91ae32.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjAzNzMxOTcsIm5iZiI6MTc2MDM3Mjg5NywicGF0aCI6Ii84NjU2MTEyNC8yNjg0OTAyNTktY2ViMmViNWEtZmJiYy00OTU1LTg1NTktYmEyYzdmOTFhZTMyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDEzVDE2MjgxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE0ODFjYmU2Y2IzMzQ2MzM2YzA5ZWJmYWVkOTliOTJiZjE0MjU2NmVmZWZlNjUzM2UzMDZhMWY0YzFkNzM3Y2YmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.BVws9Kp5PPZWJeD-KiUaWm7kxR0xel7HAASuv7RrtMY
https://private-user-images.githubusercontent.com/86561124/268490346-541dd772-bcee-4206-83fc-9fd2b48fbc6b.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjAzNzMxOTcsIm5iZiI6MTc2MDM3Mjg5NywicGF0aCI6Ii84NjU2MTEyNC8yNjg0OTAzNDYtNTQxZGQ3NzItYmNlZS00MjA2LTgzZmMtOWZkMmI0OGZiYzZiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDEzVDE2MjgxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTcwNTRlMjM2NmU0MzM5MmM4ZDQ5MTEyZWMxNzg5YjkzYTY4YjA4NjcwZWZiYTM0ZGQ1MzVhMGRhNzZkY2Y2NmUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.3dRfi_AuJcmxhWJ7k9xzbVUKcIq_ZrBthuKdXfJvu7s


The Starbucks Website Analysis

The website was designed in such a way to pull all the customers to its Rewards program , which makes intutive sense since Starbucks is earning free money from the intrest .
https://private-user-images.githubusercontent.com/86561124/268487290-d174a74b-e9aa-4673-bf1f-b69ef68093c9.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjAzNzMxOTcsIm5iZiI6MTc2MDM3Mjg5NywicGF0aCI6Ii84NjU2MTEyNC8yNjg0ODcyOTAtZDE3NGE3NGItZTlhYS00NjczLWJmMWYtYjY5ZWY2ODA5M2M5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDEzVDE2MjgxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWY3Mjc0NzM3OWE2NzQ3ZWFjYzcxNzQzYmYyZDJkNzljOWU3NmFmMDcxNmY5YmZlZDllYmQ1NDExM2JjMGI5MmQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.aCAYTS-woNA9CZOV_dGsqd-UAu5-KyB7YBvFIcQ46o0


The prices weren't revealed until the billing time, since the feeling of "loosing" money would drive away customers.
https://private-user-images.githubusercontent.com/86561124/268487401-bd2f5ef0-8b55-4ec7-adcd-f06f9086b373.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjAzNzMxOTcsIm5iZiI6MTc2MDM3Mjg5NywicGF0aCI6Ii84NjU2MTEyNC8yNjg0ODc0MDEtYmQyZjVlZjAtOGI1NS00ZWM3LWFkY2QtZjA2ZjkwODZiMzczLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDEzVDE2MjgxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTc1YmNmOGQyMzY0N2M3MGE5NDY5ODVmOWEzZjU2YTY1NTkxYTE1Nzc1NzgwNjI4YTMxMWQxYTNmZmI5NDU5OWImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.6CsfXv5GsDxfk_jYUemIt08Wyr1eIsj_yTM8o00WjVs


Simple, and clear cut message to anyone who opens the rewards tab. Luring them to join rewards program. Marketing in its true sense.
https://private-user-images.githubusercontent.com/86561124/268487534-c56cbacf-6848-4f34-87a0-517aa40e802d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjAzNzMxOTcsIm5iZiI6MTc2MDM3Mjg5NywicGF0aCI6Ii84NjU2MTEyNC8yNjg0ODc1MzQtYzU2Y2JhY2YtNjg0OC00ZjM0LTg3YTAtNTE3YWE0MGU4MDJkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTEwMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUxMDEzVDE2MjgxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTJjZWEwODNhMzliYmFlNDdiNDJlYTk3MTFkZjA5YzI2YWVjMWMxMzFmZWNkYjMwODIwMzJhYzAwZDJhYmRkMWYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.nVfSKZPOK_W3HH19Vt5xHaVHI-klMnpLNPPS5zl_9ZY
