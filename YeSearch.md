YeSearch From paper "[From Word Embeddings To Document Similarities for
Improved Information Retrieval in Software Engineering](https://www.researchgate.net/publication/296526040_From_Word_Embeddings_To_Document_Similarities_for_Improved_Information_Retrieval_in_Software_Engineering?enrichId=rgreq-f729de9f56d0b7dc11c329ba15ea3574-XXX&enrichSource=Y292ZXJQYWdlOzI5NjUyNjA0MDtBUzo2MTg5NzIzMDcyNzU3NzlAMTUyNDU4NTkwNjcwNw%3D%3D&el=1_x_3&_esc=publicationCoverPdf)".

# Code Structures
 - `main_yesearch.py`: The main entry for YeSearch model, including train, preprocess and evaluation tasks.
 
 - `yesearch\skipgram.py`: Train word embedding model via improved skip-gram with negative sample method.
 
 - `yesearch\code_search.py` : Evaluation and searching API for yesearch model.
 
 - `yesearch\configs.py`: Configurations for models. 

# Usage

## Data Preparation
* Download [Cosbench dataset](https://github.com/BASE-LAB-SJTU/CosBench).
* Set the path of the codebase of CosBench to `Configs.py/origin_codebase_dir`.
* download the [code stopwords](https://github.com/BASE-LAB-SJTU/CSES_IR/blob/master/src/test/resources/stopwords/codeStopWord) and [english stopwords](https://github.com/BASE-LAB-SJTU/CSES_IR/blob/master/src/test/resources/stopwords/codeQueryStopWord) documents and put them in `nltk_data/corpora/stopwords`. (This path depends on where `nltk` is located.).

## Configurations
* Set the parameters in `yesearch\configs.py`.

## Train
* Set the path of the training dataset to `Configs.py/train_database`.
* Run:
   ```bash
   python main_yesearch.py --mode train
   ```  

## Preprocess
* Run:
   ```bash
   python main_yesearch.py --mode preprocess
   ```  

## Evaluation
* The Training and Preprocessing is needed before evaluation.
* Set the path of the QAset of CosBench to `yesearch/configs.py/eval_query`.
* Set the output path of evaluation result to `yesearch/configs.py/eval_log`.
* Run:
   ```bash
   python main_yesearch.py --mode eval
   ```      