Help on module tweet_preprocessor:

NAME

    tweet_preprocessor

DESCRIPTION

    Author: Anwesh Tuladhar <anwesh.tuladhar@gmail.com>
    Website: https://anwesht.github.io/

FUNCTIONS

    gen_vocab(args)
    
    get_tweet_obj(tweet)
        Retrieve the inner most tweet information.
        
        Quoted tweet gets preference over retweeted status.
        
        Args:
            tweet: The current level of tweet obj.
        
        Returns:
            tweet (json obj): The inner most tweet obj.
    
    parse_entities(e)
        Parse the entities json object
        
        Args:
            e: the entities json object
                entities: {
                    "hashtags" : [ ... ],
                    "urls": [ ... ]
                    "user_mentions": [ ... ]
                }
        
        Returns:
            tweet_text, hashtags, urls : where,
                    tweet_text (str): complete tweet text
                    hashtags (list): list of hashtags in the tweet
                    urls (list): list of urls in the tweet
    
    parse_extended_tweet(et)
        Extract the complete tweet text, hashtags and urls from the given extended_tweet object.
        Args:
            et (dict): The inner most tweet object.
        
        Returns:
            tweet_text, hashtags, urls : where,
                    tweet_text (str): complete tweet text
                    hashtags (list): list of hashtags in the tweet
                    urls (list): list of urls in the tweet
    
    parse_tweet(t)
        Extract the complete tweet text, hashtags and urls from the given tweet object.
        Args:
            t (dict): The inner most tweet object.
        
        Returns:
            tweet_text, hashtags, urls : where,
                    tweet_text (str): complete tweet text
                    hashtags (list): list of hashtags in the tweet
                    urls (list): list of urls in the tweet
    
    process_tweet(tweet)
        Process a tweet
        
        Args:
            tweet: The tweet obj from which to extract info.
        
        Returns:
            tweet_text, hashtags, urls : where,
                    tweet_text (str): complete tweet text
                    hashtags (list): list of hashtags in the tweet
                    urls (list): list of urls in the tweet
    
    process_tweets(args)
        Process the tweets in the given file.
        
        Extracts the complete tweet text and hashtags, tokenizes them using the Stanford Tokenizer and
        writes 1000 tweets per file. The tokenized tweet text will not include the hashtags and any urls.
        
        Output format:
            {"text": "<space separated tokens for tweet>", "hashtags": "<space separated hashtags>"}
        
        Args:
            args: The parsed arguments.
        
        Returns:
            void.
    
    tokenize_tweet(t)
        Use the Stanford's PTBTokenizer to tokenize the tweet.
        Requires Stanford CoreNLP Server to be running.
        For setup information see: [
            https://stanfordnlp.github.io/CoreNLP/index.html,
            https://www.khalidalnajjar.com/setup-use-stanford-corenlp-server-python/
        ]
        Here we use the wrapper from `nltk` package instead of stanfordcorenlp
        
        From the directory where you setup the stanford NLP, Run the server:
        java -mx4g -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -annotators "tokenize,ssplit,pos,lemma,parse,sentiment" -port 9000 -timeout 30000
        
        Args:
            t: The tweet to be tokenized
        
        Returns:
            t (generator): A generator for the list of tokens generated from the tweet.

DATA

    LOG_FMT = '%(asctime)s: %(threadName)s: %(levelname)s: %(message)s'
    parser = ArgumentParser(prog='pydoc.py', usage=None, desc...atter'>, c...
    subparsers = _SubParsersAction(option_strings=[], dest='cmd',...=True)...
    tokenizer_subparser = ArgumentParser(prog='pydoc.py tokenize', usage=N...
    vocab_subparser = ArgumentParser(prog='pydoc.py vocab', usage=None...a...

AUTHOR

    Anwesh Tuladhar

FILE

    /Users/atuladhar/projects/social_media_mining/twitter-hashtag-generator/tweet_preprocessor.py


