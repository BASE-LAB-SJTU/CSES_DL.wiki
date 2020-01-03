CodeNN/DeepCS of the paper [Deep Code Search](https://guxd.github.io/papers/deepcs.pdf). The code is based on [guxd/deep-code-search](https://github.com/guxd/deep-code-search)， and we added some evaluation code based on our evaluation needs. The author of the paper has updated the code in their [Github project](https://github.com/guxd/deep-code-search), and we recommend using this new version since the code we provide is based on the old version.

In the [experiments](https://github.com/BASE-LAB-SJTU/CosBench#evaluation), because the author did not release the training model at that time, we trained the model ourselves. At present, the author has released a [training model](https://drive.google.com/drive/folders/1HWkJ3nTJqGoWMlyh4sBMgbjuvgLl8bsm), and it should be used afterwards. However, experimental results may vary due to differences in models and potential answers we got.

# Dependency
> Tested in Ubuntu 16.04
* Python 3.6
* Keras 2.0.0 or newer
* Tensorflow or Theano 0.8.0~0.9.1
* gensim 3.4.0

# Code Structures
 - `main_deepcs.py`: The main entry for code search, including 5 sub-tasks:
     1) Train: train code/desc representation models; 
     2) Eval: evaluate the learnt code/desc representation models; 
     3) Code Embedding: encode code into vectors and store them to a file; 
     4) Search: search relevant code for a given query.
     5) Faster Evaluate: evaluate the learnt code/desc representation models with multithread and codebase in vector representation. 
    
 - `DeepCS\models.py`: Neural network models for code/desc representation and similarity measure. 
 
 - `DeepCS\configs.py`: Configurations for models. 
 
 - `DeepCS\code_searcher.py`: Implementation of DeepCS model, including loading data and execute sub-tasks described by `main_deepcs.py`
 
# Usage
## Train, Search, Origin Evaluation
* The usage of them could be found in [guxd/deep-code-search](https://github.com/guxd/deep-code-search)

## Our Evaluation
### Data Preparation
* Download [Cosbench dataset](https://github.com/BASE-LAB-SJTU/CosBench).
* Set the path of the codebase of CosBench to `deepcs/configs.py/eval_codebase_json_dir`.
* download the [code stopwords](https://github.com/BASE-LAB-SJTU/CSES_IR/blob/master/src/test/resources/stopwords/codeStopWord) and [english stopwords](https://github.com/BASE-LAB-SJTU/CSES_IR/blob/master/src/test/resources/stopwords/codeQueryStopWord) documents and put them in `nltk_data/corpora/stopwords`. (This path depends on where `nltk` is located.).

### Configurations
* Set the parameters in `deepcs/configs.py`.

### Preprocessing
* Run:
   ```bash
   python main_deepcs.py --mode save_codebase
   ```  
### Faster Evaluation
* The Training and Preprocessing is needed before evaluation.
* Set the path of the QAset of CosBench to `deepcs/configs.py/eval_query`.
* Set the output path of evaluation result to `deepcs/configs.py/eval_log`.
* Run:
   ```bash
   python main_deepcs.py --mode faster_eval
   ```  