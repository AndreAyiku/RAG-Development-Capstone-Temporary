## File Descriptions

There are a total of 6 files currently in the repository, each file has been used to reach the progress i have so far

The **experiment.ipynb** and **Reddit_Data_Finetuning.ipynb** files have the inital codes I was using which led to the model becoming a classification model, which we did not want

**Experiment** just shows me testing the loaded gemma3b model
**Reddit_Data_Finetuning** shows the initial training code I used

### Currently

After doing research in Retrieval-Augmented Generation, mainly from Cremanshi et al(2025), I decided to use they're work to guide mine
In extracting the data, I had to utilise selluim to automize a web browser to scrape the data from the ICD-10 because I could not scrape direclty from the website and requesting an API key would have been a long process
This was done in **ICD-10_DataScraping.ipynb**

I then followed Cremanshi et al's methodolofy and converted the data to numerical data through **Embeddings_Generation_For_RAG.ipynb**

**RAG_setup.ipynb** shows the class I used to setup the Gemma3b model as a chat bot and implement the RAG methodology
