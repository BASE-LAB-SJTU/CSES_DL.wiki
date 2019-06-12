# ML Code Search
Combined representation of the paper [Deep Code Search](https://guxd.github.io/papers/deepcs.pdf) and [From Word Embeddings To Document Similarities for
Improved Information Retrieval in Software Engineering](https://www.researchgate.net/publication/296526040_From_Word_Embeddings_To_Document_Similarities_for_Improved_Information_Retrieval_in_Software_Engineering?enrichId=rgreq-f729de9f56d0b7dc11c329ba15ea3574-XXX&enrichSource=Y292ZXJQYWdlOzI5NjUyNjA0MDtBUzo2MTg5NzIzMDcyNzU3NzlAMTUyNDU4NTkwNjcwNw%3D%3D&el=1_x_3&_esc=publicationCoverPdf)

## Dependency
> Tested in Ubuntu 16.04
* Python 3.6
* Keras 2.0.0 or newer
* Tensorflow or Theano 0.8.0~0.9.1
* gensim 3.4.0

## Code Structures
 - `main_deepcs.py`: The main entry for code search, including six sub-tasks:
     1) Train: train code/desc representation models; 
     2) Eval: evaluate the learnt code/desc representation models; 
     3) Code Embedding: encode code into vectors and store them to a file; 
     4) Search: search relevant code for a given query.
     5) Fast Evaluate: evaluate the learnt code/desc representation models on small scaled and custom dataset
     
 - `main_wordebd.py`: The main entry for Word Embedding and Document Similarity model, including one evaluation task.
 
 - `evaluate_metrics.py`: Implementation of evaluating metrics for measuring the effectiveness of the two models, including
    MRR, MAP, NDCG, Precision, Recall, F-measure, First Position...
    
 - `DeepCS\models.py`: Neural network models for code/desc representation and similarity measure. 
 
 - `DeepCS\configs.py`: Configurations for models defined in the `models.py`. 
 
 - `DeepCS\CodeSeacher.py`: Implementation of DeepCS model, including loading data and execute sub-tasks described by `main_deepcs.py`
 
 - `WordEmbedding\preprocessUtil.py`: Preprocessing of training data including stop-word removal and stemming
 
 - `WordEmbedding\skip-gram-gensim.py`: Train word embedding model via improved skip-gram with negative sample method.
 
 - `WordEmbedding\wordEmbeddingForCode.py` : Evaluation and searching API for word embedding and document similarity model.
 

## Usage
    
   ### DeepCS model
   #### Data Preparation
  The `/data` folder provides a small sample dataset for quick running. 
  To train and test DeepCS model:
  1) Download and unzip real dataset from [Google Drive](https://drive.google.com/drive/folders/1GZYLT_lzhlVczXjD6dgwVUvDDPHMB6L7?usp=sharing) or [Baidu Pan](https://pan.baidu.com/s/1U_MtFXqq0C-Qh8WUFAWGvg) for Chinese users.
  2) Replace each file in the `/data` folder with the corresponding real file. 
   #### Configuration
   Edit hyper-parameters and settings in `config.py`
   #### Train
   ```bash
   python main_deepcs.py --mode train
   ```
   #### Code Embedding
   ```bash
   python main_deepcs.py --mode repr_code
   ```
   #### Search
   ```bash
   python main_deepcs.py --mode search
   ``` 
   #### Evaluation on custom DataSet
   Prepare testing querys under `/data/eval`
   ```
   python main_deepcs.py --mode fast_eval --path "json dir path"
   ```
   
   ### Word Embedding and Document Similarity model
   #### Data Preparation
   The `/data/train` folder contains pure text wording embedding train data
   #### Train
   ```bash
   python main_wordebd.py --mode train
   ```
   #### Eval
   ```bash
   python main_wordebd.py --mode eval --path "json dir path"
   ```      