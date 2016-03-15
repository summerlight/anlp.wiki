From Stanford NLP class(http://cs224d.stanford.edu/lectures/CS224d-Lecture5.pdf)

1. Define Task:    
  * Example: Summarization    
1. Define Dataset 
  1. Search for academic datasets        
    * They already have baselines   
    * E.g.: Document Understanding Conference  (DUC)       
  1. Define your own (harder, need more new baselines)  
    * If you're a graduate student: connect to your research    
    * Summarization, Wikipedia: Intro paragraph and rest of large article  
    * Be creative: Twitter, Blogs, News
1. Define your metric  
  * Search online for well established metrics on this task    
  * Summarization: Rouge (Recall-Oriented Understudy for Gisting Evaluation) which defines n-gram overlap to human summaries
1. Split your dataset!    
  * Train/Dev/Test
  * Academic dataset often come pre-split   
  * Don't look at the test split until ~1 week before deadline!   
1. Establish a baseline    
  * Implement the simplest model (often logistic regression on unigrams and bigrams) first   
  * Compute metrics on  train AND dev
  * Analyze errors  
  * If metrics are amazing and no  errors: done, problem was too easy, restart :)      
1. Implement existing neural  net model       
  * Compute metric on train and dev
  * Analyze output and errors  
  * Minimum bar for this class 
1. Always be close to your data!   
  * Visualize the dataset 
  * Collect summary statistics    
  * Look at errors  
  * Analyze how different hyperparameters affect performance 
1. Try out different model variants    
  * Soon you will have more options  
  * Word vector averaging model (neural bag of words)  
  * Fixed window neural model   
  * Recurrent neural network 
  * Recursive neural network 
  * Convolutional neural network 