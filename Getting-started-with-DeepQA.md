# GitXiv Competition: Deep Q&A

Paper:<br/> 
**A Neural Conversation Model**<br/>
_Oriol Vinyals, Quoc Le_<br/>
http://arxiv.org/abs/1506.05869<br/>
[v1](http://arxiv.org/abs/1506.05869v1) Fri, 19 Jun 2015 (46kb)<br/>
[v2](http://arxiv.org/abs/1506.05869v2) Tue, 23 Jun 2015 (26kb)<br/>
[v3](http://arxiv.org/abs/1506.05869v3) Wed, 22 Jul 2015 (28kb)<br/>

**Goal**: 
* Replicate the findings of the Deep Q&A research paper, preferably in collaboration with others 
* Use library of choice. 
* Upload your findings here onGitHub and post the link on this page.

### Description
A Neural Conversation Model (DeepQA) is based on recent work which proposed to use neural networks to map _sequences to sequences_: 
* Kalchbrenner, N. and Blunsom, P. Recurrent continuous translation models. In EMNLP, 2013.<br/>
([pdf](http://nal.co/papers/KalchbrennerBlunsom_EMNLP13))
* Sutskever, I., Vinyals, O., and Le, Q. V. Sequence to sequence learning with neural networks. In NIPS, 2014.<br/>
([arxiv](http://arxiv.org/abs/1409.3215)), ([reddit discussion](https://www.reddit.com/r/MachineLearning/comments/2ppojv/implementing_a_deep_lstmrnn_%C3%A0_la_sequence_to/))
* Bahdanau, D., Cho, K., and Bengio, Y. Neural machine translation by jointly learning to align and translate. arXiv preprint arXiv:1409.0473, 2014.<br/>
([arxiv](http://arxiv.org/abs/1409.0473))

### Datasets
coming...

### Benchmark
Results of input and predicted output can be tested against the original _Neural Conversation Model_ vs _Cleverbot_ results, published [here]( http://ai.stanford.edu/~quocle/QAresults.pdf).

### Helpful code
* Karpathy's RNN-char implementation (multimodal LSTM networks that's based off "Sequence to Sequence") at [GitXiv](http://gitxiv.com/posts/W6Y3pLrEAG5jmuJzz/char-rnn), in [torch](https://github.com/karpathy/char-rnn) and [python](https://gist.github.com/karpathy/d4dee566867f8291f086)