For our demo we chose to use the DebateSum dataset and clean it for our specific chatbot needs. We had to perform different kinds of data cleaning depending on the model we tried because different models have different requirements for text parsing and input. For example, in order to give the data for our demo we had to parse a document as a single token because the model couldn’t support many tokens. It all had to be in a line of text. 
EDA was performed on the dataset through text preprocessing, tokenization, and feature engineering to keep relevant columns. This helped establish the pipeline. 

When we attempted to implement the OpenAI Model Fine Tuning we had to convert our document into the prompt-completion format in jsonl. To address this, we converted the Full Document column into the ‘completion’ column, and the extract column, into the ‘prompt’. Otherwise, we would run into errors about the format’s incompatibility.  Text had to be converted into .csv or .txt file types for a regular OpenAI API key read.

After EDA, the debatesum documents were uploaded to a huggingface repository: https://huggingface.co/asaurasieu/debatebot. Uploading our specific test dataset online helped us scale its size and implement flexibility at the time of attempting to connect it to other models. 

After the midterm, we began to explore many different model options, and the chat template was unique for each model done. Initially, all the 3 models were fine-tuned using alternative datasets, primarily to establish suitable chat templates. 
Since each model required a unique data format, the data was properly adapted to meet each model's needs. Additionally, data preprocessing was performed on testing data to determine if the models were actually being fine-tuned.
