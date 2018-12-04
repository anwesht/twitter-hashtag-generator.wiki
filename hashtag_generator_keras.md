Help on module hashtag_generator_keras:

NAME
    hashtag_generator_keras

DESCRIPTION
    # Author: Anwesh Tuladhar <anwesh.tuladhar@gmail.com>
    # Website: https://anwesht.github.io/

CLASSES
    builtins.object
        Batcher
        Example
        KerasModel
        Vocab
    Batch(builtins.tuple)
        Batch
    
    class Batch(Batch)
     |  Wrapper class for named tuples, to allow for flexibily in returning different outputs.
     |  
     |  Method resolution order:
     |      Batch
     |      Batch
     |      builtins.tuple
     |      builtins.object
     |  
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from Batch:
     |  
     |  __getnewargs__(self)
     |      Return self as a plain tuple.  Used by copy and pickle.
     |  
     |  __repr__(self)
     |      Return a nicely formatted representation string
     |  
     |  _asdict(self)
     |      Return a new OrderedDict which maps field names to their values.
     |  
     |  _replace(_self, **kwds)
     |      Return a new Batch object replacing specified fields with new values
     |  
     |  ----------------------------------------------------------------------
     |  Class methods inherited from Batch:
     |  
     |  _make(iterable, new=<built-in method __new__ of type object at 0x107be1000>, len=<built-in function len>) from builtins.type
     |      Make a new Batch object from a sequence or iterable
     |  
     |  ----------------------------------------------------------------------
     |  Static methods inherited from Batch:
     |  
     |  __new__(_cls, encoder_inputs, decoder_inputs, decoder_targets)
     |      Create new instance of Batch(encoder_inputs, decoder_inputs, decoder_targets)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from Batch:
     |  
     |  encoder_inputs
     |      Alias for field number 0
     |  
     |  decoder_inputs
     |      Alias for field number 1
     |  
     |  decoder_targets
     |      Alias for field number 2
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes inherited from Batch:
     |  
     |  _fields = ('encoder_inputs', 'decoder_inputs', 'decoder_targets')
     |  
     |  _source = "from builtins import property as _property, tupl..._itemget...
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from builtins.tuple:
     |  
     |  __add__(self, value, /)
     |      Return self+value.
     |  
     |  __contains__(self, key, /)
     |      Return key in self.
     |  
     |  __eq__(self, value, /)
     |      Return self==value.
     |  
     |  __ge__(self, value, /)
     |      Return self>=value.
     |  
     |  __getattribute__(self, name, /)
     |      Return getattr(self, name).
     |  
     |  __getitem__(self, key, /)
     |      Return self[key].
     |  
     |  __gt__(self, value, /)
     |      Return self>value.
     |  
     |  __hash__(self, /)
     |      Return hash(self).
     |  
     |  __iter__(self, /)
     |      Implement iter(self).
     |  
     |  __le__(self, value, /)
     |      Return self<=value.
     |  
     |  __len__(self, /)
     |      Return len(self).
     |  
     |  __lt__(self, value, /)
     |      Return self<value.
     |  
     |  __mul__(self, value, /)
     |      Return self*value.n
     |  
     |  __ne__(self, value, /)
     |      Return self!=value.
     |  
     |  __rmul__(self, value, /)
     |      Return self*value.
     |  
     |  count(...)
     |      T.count(value) -> integer -- return number of occurrences of value
     |  
     |  index(...)
     |      T.index(value, [start, [stop]]) -> integer -- return first index of value.
     |      Raises ValueError if the value is not present.
    
    class Batcher(builtins.object)
     |  Methods defined here:
     |  
     |  __init__(self, filepath, tweet_vocab, hashtag_vocab, hps)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  create_training_batches(self)
     |      Creates a training sequence for the current file.
     |      
     |      All sequences (encoder_inputs, decoder_inputs and decoder_targets) are padded to the max length of
     |      the corresponding sequence in this file.
     |      
     |      Required format of the input file:
     |      {'text': <tweet tokens>, 'hashtags': <hashtag tokens>}
     |      
     |      Shapes of sequences:
     |      encoder_inputs: [<num_examples>, <max_tweet_sequence_length>]
     |      decoder_inputs: [<num_examples>, <max_hashtag_sequence_length>]
     |      decoder_targets: [<num_examples>, <max_hashtag_sequence_length>, <num_hashtag_vocab>]
     |      
     |      The decoder targets is converted into a onehot encoded vector as the model ouputs categorical probabilities.
     |  
     |  get(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Example(builtins.object)
     |  Class representing a train/val/test example.
     |  
     |  Methods defined here:
     |  
     |  __init__(self, tweet, hashtags, tweet_vocab, hashtags_vocab, hps)
     |      Initializes the Example. Produces the the encoder, decoder and target
     |      sequences, which are stored in self.
     |      
     |      Note: Out-Of-Vocabulary words -> OOV
     |      
     |      Args:
     |        tweet (str): source text: each token is separated by a single space.
     |        hashtags (str): Each hashtag is separated by a single space.
     |        tweet_vocab: Tweet Vocabulary object
     |        hashtags_vocab: Hashtag Vocabulary object
     |        hps: hyperparameters
     |  
     |  get_dec_inp_targ_seqs(self, hashtags, start_id, stop_id)
     |      Given the reference hashtags as a sequence of tokens, return the input sequence for the decoder,
     |      and the target sequence which we will use to calculate loss.
     |      The input sequence must start with the start_id and the target sequence must end with the stop_id.
     |      
     |      Args:
     |        hashtags: List of ids (integers)
     |        start_id: integer
     |        stop_id: integer
     |      
     |      Returns:
     |        inp: sequence length starting with start_id
     |        target: sequence same length as input, ending with stop_id
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class KerasModel(builtins.object)
     |  Methods defined here:
     |  
     |  __init__(self, hps, tweet_vocab, hashtag_vocab)
     |      This class holds 3 models:
     |      1. Training Model: Encoder-Decoder RNN with:
     |          inputs: a. Encoder input: vectorized tweet tokens
     |                  b. Decoder input: vectorized hashtag token
     |          outputs: Decoder targets: onehot encoded hashtag tokens for training.
     |      
     |      2. Inference Encoder: Encoder for inference mode. Shares all weights with training model
     |      3. Inference Decoder: Decoder for inference mode. Shares all weights with training model
     |      
     |      Args:
     |          hps (NamedTuple): Hyper-parameters to use for the model
     |          tweet_vocab (Vocab): Instance of class Vocab for tweets
     |          hashtag_vocab (Vocab): Instance of class Vocab for hashtags
     |  
     |  build_graph(self)
     |      Build the Encoder-Decoder RNN network for training and inference.
     |  
     |  load_model_from_file(self)
     |  
     |  one_hot_decode(self, encoded_seq)
     |      # decode a one hot encoded string
     |  
     |  predict_sequence(self, sourcefile, n_steps=5, num_tweets=10)
     |      # generate target given source sequence
     |  
     |  run_inference(self)
     |  
     |  run_training(self)
     |      Runs training iterations, logging loss to screen and writing summaries
     |  
     |  save_model(self, epoch)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Vocab(builtins.object)
     |  Methods defined here:
     |  
     |  __init__(self, vocab_file, log_root, min_vocab_count=10)
     |      Class to track vocabulary used in tweets and hashtags
     |      
     |      Args:
     |          vocab_file: Path to vocab file.
     |      
     |          Note: vocab_file is generated using tweet_preprocessor.py
     |          The format of this file is:
     |          <word> <number of times it appeared in the entire corpus>
     |  
     |  id2word(self, i)
     |  
     |  size(self)
     |  
     |  word2id(self, w)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS
    main(args)

DATA
    END_HASHTAG = '</h>'
    LOG_FMT = '%(asctime)s: %(threadName)s: %(levelname)s: %(message)s'
    PAD_TOKEN = '<PAD>'
    START_HASHTAG = '<h>'
    UNKNOWN_TOKEN = '<UNK>'
    parser = ArgumentParser(prog='pydoc.py', usage=None, desc...atter'>, c...

AUTHOR
    Anwesh Tuladhar

FILE
    /Users/atuladhar/projects/social_media_mining/twitter-hashtag-generator/hashtag_generator_keras.py


