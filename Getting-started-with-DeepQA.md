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
http://opendata.stackexchange.com/questions/5589/movie-script-database

### Benchmark
Results of input and predicted output can be tested against the original _Neural Conversation Model_ vs _Cleverbot_ results, published [here]( http://ai.stanford.edu/~quocle/QAresults.pdf).

## Sequence to sequence learning - existing examples & code
As the model used in the paper is [Sequence to sequence learning](http://arxiv.org/abs/1409.3215) (seq2seq) by Ilya Sutskever, Oriol Vinyals, and Quoc V. Le it would make sense to start there. Various code samples can be found which do relatively similar things:
* _"Recurrent Neural Network Regularization"_: LSTMs with dropout by the very same Ilya Sutskever & Oriol Vinyals, as well as Wojciech Zaremba. Code and paper at [GitXiv](http://gitxiv.com/posts/Y9BHBycniQ8YsuDWo/recurrent-neural-network-regularization-with-lstm-units)
* _"Learning to Execute"_: The previous LSTM variant on text sequences by Wojciech Zaremba and Ilya Sutskever, code and paper at [GitXiv](http://gitxiv.com/posts/pehK4KuLhEDGMLE7i/learning-to-execute)
* _"Generating Sequences With Recurrent Neural Networks"_: LSTMs on text sequences by Alex Graves, code and paper also at [GitXiv](http://gitxiv.com/posts/8K4zue2oTA4Zb9fZH/generating-handwriting-with-recurrent-neural-networks)
* _"RNN-char"_: multimodal RNN, LSTM, and GRU networks based off "Sequence to Sequence" by Andrej Karpathy at [GitXiv](http://gitxiv.com/posts/W6Y3pLrEAG5jmuJzz/char-rnn), in [torch](https://github.com/karpathy/char-rnn) and [python](https://gist.github.com/karpathy/d4dee566867f8291f086)
* _"A Neural Network for Factoid Question Answering over Paragraphs"_: A QA model using a dependency-tree RNN (DT-RNN) by Mohit Iyyer, Jordan Boyd-Graber, Leonardo Claudino, Richard Socher and Hal Daum´e III, code and paper also at [GitXiv](http://gitxiv.com/posts/5ph2ZnRnCwspr257Z/a-neural-network-for-factoid-question-answering-over)