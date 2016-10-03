### Welcome to the Twitter-Sentiment-Analysis wiki!

### Twitter Sentiment Analysis on #MLB - MAJOR LEAGUE BASEBALL

### Teams
### --------
### #RAYS - TAMPA BAY RAYS
### #ORIOLES - BALTIMORE ORIOLES
### #ROCKIES - COLORADO ROCKIES
### #NATIONALS - WASHINGTON NATIONALS
### #DODGERS - LOS ANGELES DODGERS
### #MARINERS - SEATTLE MARINERS
### #TIGERS - DETROIT TIGERS
### #CARDINALS - ST.LOUIS CARDINALS
### #PIRATES - PITTSBURGH PIRATES
### #ANGELS - LOS ANGELES ANGELS


### Setting up Twitter
### ----------------------
### doInstall <- TRUE # Change to FALSE if you don't want packages installed.
### toInstall <- c("ROAuth", "twitteR", "streamR", "ggplot2", "stringr", "tm", "RCurl", "maps", "Rfacebook", "topicmodels", "devtools")

### # Step 1: go to apps.twitter.com and sign in
### # Step 2: click on "Create New App"
### # Step 3: fill name, description, and website (it can be anything, even google.com)
### # (make sure you leave 'Callback URL' empty)
### # Step 4: Agree to user conditions
### # Step 5: copy consumer key and consumer secret and paste below

### library(ROAuth)
### requestURL <- "https://api.twitter.com/oauth/request_token"
### accessURL <- "https://api.twitter.com/oauth/access_token"
### authURL <- "https://api.twitter.com/oauth/authorize"
### consumerKey <- "xxxxxxxxxxxxxxxxxxxxxx"
### consumerSecret <- "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
### my_oauth <- OAuthFactory$new(consumerKey=consumerKey, consumerSecret=consumerSecret, requestURL=requestURL, accessURL=accessURL, authURL=authURL)

### # run this line and go to the URL that appears on screen
### my_oauth$handshake(cainfo = system.file("CurlSSL", "cacert.pem", package = "RCurl"))

### #save for later use for Windows
### save(my_oauth, file="twitter authentication.Rdata")

### accessToken = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
### accessSecret = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'

### library(twitteR)
### setup_twitter_oauth(consumer_key=consumerKey, consumer_secret=consumerSecret,
### access_token=accessToken, access_secret=accessSecret)

### library(twitteR)
### library(plyr) #Tools for splitting, applying and combining data
### library(ggplot2) #An Implementation of the Grammar of Graphics
### library(wordcloud) #Plot a cloud of words shared across documents
### library(RColorBrewer) #ColorBrewer Palettes
### library(streamR) #Access to Twitter Streaming API via R

### Scraping Twitter
### ---------------------
### filterStream( file.name="team.json", track="MLB", tweets=1000, oauth=my_oauth)
### #Connect to Twitter Streaming API and return public statuses that match one or more filter predicates.
### #searchTwitter - This function will issue a search of Twitter based on a supplied search string.

### rays.tweets <- searchTwitter('#Rays', n=2000, lang="en")
### orioles.tweets <- searchTwitter('#Orioles', n=2000, lang="en")
### rockies.tweets <- searchTwitter('#Rockies', n=2000, lang="en")
### nationals.tweets<-searchTwitter('#Nationals',n=2000,lang="en")
### dodgers.tweets <- searchTwitter('#Dodgers', n=2000, lang="en")
### mariners.tweets <- searchTwitter('#Mariners', n=2000, lang="en")
### tigers.tweets <- searchTwitter('#Tigers', n=2000, lang="en")
### cardinals.tweets <- searchTwitter('#Cardinals', n=2000, lang="en")
### pirates.tweets <- searchTwitter('#Pirates', n=2000, lang="en")
### angels.tweets <- searchTwitter('#Angels', n=2000, lang="en")
### output text (laply [plyr] : For each element of a list, apply function then combine results into an array.)
### rays.text = laply(rays.tweets, function(t) t$getText())
### orioles.text = laply(orioles.tweets, function(t) t$getText())
### rockies.text = laply(rockies.tweets, function(t) t$getText())
### nationals.text = laply(nationals.tweets, function(t) t$getText())
### dodgers.text = laply(dodgers.tweets, function(t) t$getText())
### mariners.text = laply(mariners.tweets, function(t) t$getText())
### tigers.text = laply(tigers.tweets, function(t) t$getText())
### cardinals.text = laply(cardinals.tweets, function(t) t$getText())
### pirates.text = laply(pirates.tweets, function(t) t$getText())
### angels.text = laply(angels.tweets, function(t) t$getText())

### Striping out funny characters and emoticons [gsub - Pattern Matching and Replace all occurrences]
### -------------------------------------------------------
### rays.text = gsub("[^[:alnum:]|^[:space:]]", "", rays.text)
### orioles.text = gsub("[^[:alnum:]|^[:space:]]", "", orioles.text)
### rockies.text = gsub("[^[:alnum:]|^[:space:]]", "", rockies.text)
### nationals.text = gsub("[^[:alnum:]|^[:space:]]", "", nationals.text)
### dodgers.text = gsub("[^[:alnum:]|^[:space:]]", "", dodgers.text)
### mariners.text = gsub("[^[:alnum:]|^[:space:]]", "", mariners.text)
### tigers.text = gsub("[^[:alnum:]|^[:space:]]", "", tigers.text)
### cardinals.text = gsub("[^[:alnum:]|^[:space:]]", "", cardinals.text)
### pirates.text = gsub("[^[:alnum:]|^[:space:]]", "", pirates.text)
### angels.text = gsub("[^[:alnum:]|^[:space:]]", "", angels.text)

### Loading Dictionary Words
### -------------------------------
### pos.words <- scan('/Users/srava_000/Downloads/opinion-lexicon-English/positive-words.txt',
### what='character', comment.char=';')
### neg.words <- scan('/Users/srava_000/Downloads/opinion-lexicon-English/negative-words.txt',
### what='character', comment.char=';')

### Sentiment Analysis function
### ----------------------------------
### score.sentiment = function(sentences, pos.words, neg.words, .progress='none')
### {
### require(plyr)
### require(stringr)
### scores = laply(sentences, function(sentence, pos.words, neg.words) {
### # clean up sentences punctuations, Emoticons etc.,
### sentence = gsub('[[:punct:]]', '', sentence) #punctuations
### sentence = gsub('[[:cntrl:]]', '', sentence) #emoticons
### sentence = gsub('\\d+', '', sentence) #
### sentence = tolower(sentence) #to make tweets to lower case
### word.list = str_split(sentence, '\\s+') # split into words str_split is in the stringr package

### #sometimes a list() is one level of hierarchy too much
### words = unlist(word.list)

### # compare our words to the dictionaries of positive & negative terms
### pos.matches = match(words, pos.words)
### neg.matches = match(words, neg.words)

### # match() returns the position of the matched term or NA
### # we just want a TRUE/FALSE true=1 & false=0:
### pos.matches = !is.na(pos.matches)
### neg.matches = !is.na(neg.matches)
### score = sum(pos.matches) - sum(neg.matches)
### return(score)
### }, pos.words, neg.words, .progress=.progress )
### scores.df = data.frame(score=scores, text=sentences)
### return(scores.df)
### }

### Score to each team’s tweet recorded
### ---------------------------------------------
### rays.scores <- score.sentiment(rays.text, pos.words, neg.words, .progress='text')
### orioles.scores <- score.sentiment(orioles.text, pos.words, neg.words, .progress='text')
### rockies.scores <- score.sentiment(rockies.text, pos.words, neg.words, .progress='text')
### nationals.scores <- score.sentiment(nationals.text, pos.words, neg.words, .progress='text')
### dodgers.scores <- score.sentiment(dodgers.text, pos.words, neg.words, .progress='text')
### mariners.scores <- score.sentiment(mariners.text, pos.words, neg.words, .progress='text')
### tigers.scores <- score.sentiment(tigers.text, pos.words, neg.words, .progress='text')
### cardinals.scores <- score.sentiment(cardinals.text, pos.words, neg.words, .progress='text')
### pirates.scores <- score.sentiment(pirates.text, pos.words, neg.words, .progress='text')
### angels.scores <- score.sentiment(angels.text, pos.words, neg.words, .progress='text')

### Give a name to each team
### --------------------------------
### rays.scores$team = 'Tampa Bay Rays'
### rays.scores$code = 'Rays'
### orioles.scores$team = 'Baltimore Orioles'
### orioles.scores$code = 'Orioles'
### rockies.scores$team = 'Colorado Rockies'
### rockies.scores$code = 'Rockies'
### nationals.scores$team = 'Washington Nationals'
### nationals.scores$code = 'Nationals'
### dodgers.scores$team = 'Los Angeles Dodgers'
### dodgers.scores$code = 'Dodgers'
### mariners.scores$team = 'Seattle Mariners'
### mariners.scores$code = 'Mariners'
### tigers.scores$team = 'Detroit Tigers'
### tigers.scores$code = 'Tigers'
### cardinals.scores$team = 'St Louis Cardinals'
### cardinals.scores$code = 'Cardinals'
### pirates.scores$team = 'Pittsburgh Pirates'
### pirates.scores$code = 'Pirates'
### angels.scores$team = 'Los Angeles Angels'
### angels.scores$code = 'Angels'

### rbind
### ------
### t.scores = rbind(rays.scores, orioles.scores, rockies.scores, nationals.scores, dodgers.scores, mariners.scores, tigers.scores, cardinals.scores, pirates.scores, angels.scores)

### Sentiment Analysis Graph
### -------------------------------
### ggplot(data=t.scores) +
### geom_bar(mapping=aes(x=score, fill=team), binwidth=1) +
### facet_grid(team~.) +
### theme_bw() + scale_color_brewer() +
### labs(title="Sentiment Analysis of MLB Teams")

### Wordcloud
### -------------
### #sapply - applying a function to each element of a list
### tweets <- searchTwitter("#Rockies", n=1499,lang="en")
### tweets.text <- sapply(tweets, function(x) x$getText()) #Fetch the text of the Tweets
### tweets.text <- gsub("rt", "", tweets.text) # First we will remove retweet entities from the stored tweets
### tweets.text <- gsub("@\\w+", "", tweets.text) #remove all “@people”
### tweets.text <- gsub("[[:punct:]]", "", tweets.text) #remove all the punctuation
### tweets.text <- gsub("http\\w+", "", tweets.text) #remove html links, which are not required for sentiment analysis
### tweets.text <- gsub("[ |\t]{2,}", "", tweets.text) #remove unnecessary spaces (white spaces, tabs etc)
### tweets.text <- gsub("^ ", "", tweets.text)
### tweets.text <- gsub(" $", "", tweets.text)

### library("tm")
### tweets.text.corpus <- Corpus(VectorSource(tweets.text)) #build a corpus, which is a collection of text

### # VectorSource specifies that the source is character vectors.
### tweets.text.corpus <- tm_map(tweets.text.corpus, function(x)removeWords(x,stopwords()))

### #remove stop words
### install.packages("wordcloud")
### library("word cloud")
### wordcloud(tweets.text.corpus,min.freq = 2, scale=c(7,0.5),colors=brewer.pal(8, "Dark2"),
### random.color= TRUE, random.order = FALSE, max.words = 150)

### min.freq -> words with frequency below min.freq will not be plotted
### scale -> A vector of length 2 indicating the range of the size of the words
### max.words -> Maximum number of words to be plotted. least frequent terms dropped
### random.order -> plot words in random order. If false, they will be plotted in decreasing frequency