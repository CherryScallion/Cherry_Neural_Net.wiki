  Welcome to the Cherry wiki!

  Oh, OK. Does that mean I can create a wiki myself?

  Fun cool things.

  This project is initial and unfinished, it's about a noob undergraduate student who wants to do something useful during his final year in school(Maybe not.). He is trying to establish an advanced neural network for transforming EEG data to fMRI data. He hopes this project can help him gain admission to a top university's postgraduate project. And he is still working and thus there are no more details he can tell you.

  CherryScallion 31.08.25: The article I read the most is this one: https://arxiv.org/html/2502.08025v3#bib.bib11. They mentioned a model called E2fNet, and they claimed that their model performed best, but I have doubts about the results, because the data they used to train the model was preprocessed, and the data of the NT-ViT model they compared did not seem to be preprocessed. I think this will cause their model performance to be overestimated. The first thing I want to do now is to reproduce the training of the NT-ViT model based on the preprocessed data to verify whether the results of the article are feasible. To be honest, the emergence of this situation has added a lot of trouble to me. Originally, I planned to complete the optimization based on E2fNet and add two small attention modules to save computing power, but now I have to re-verify the results. I am not sure that my improved E2fNet-A model can still perform best under the premise that the NT-ViT model is trained with preprocessed data.

So I guess the significance of my research is: 1. Optimize existing models to establish a set of high-performing models as a performance benchmark. 2. Standardize model training methods. Some existing models don't undergo preprocessing, while others do. I believe that training with preprocessed datasets will result in better model performance. 3. Develop a standard benchmark method to evaluate model training results.

In the future, many people will try to build deep learning models in this field, but there is currently no unified standard for how to judge the performance of these models. I want to collect and preprocess several sets of data sets and then publish them on some public platforms so that subsequent researchers can directly download the dataset I provide for standardized running scores.

  CherryScallion 02.09.25: I've suddenly come across fMRIPrep-Docker, a completely unknown area to me. And AI told me it‘s necessary for standard and large-scale preprocessing EEG-fMRI data. I'm not sure about this, and as an undergraduate I don't have enough experience to verify whether it's correct, or whether it's acceptable in academic circles，or if I really have to learn it. And to my knowledge the professors in my college probably don't know either. They are right, even AI is so developed today, we still need professionals to judge if AI content is correct. But that's all my college can provide to me. None of professors in my school are doing or have done the work I'm doing now. I need to explore by my own.

  CherryScallion 03.09.25: Okay, I think my next step should be to first build the code for the E2fNet-A network, including weight training, and then deal with the dataset. The datasets I’m planning to use are the ‘EEG, fMRI, and NODDI dataset,’ ‘Oddball,’ and the naturalistic viewing dataset from the paper An open-access dataset of naturalistic viewing using simultaneous EEG-fMRI. Are these three datasets are suitable as benchmark performance testing datasets for this field? 

  Okey, Gemini said "The user's suggestion of this dataset likely stems from an academic study that correlated concurrently acquired functional data (resting-state EEG-fMRI) with microstructural metrics derived from the NODDI. The study's goal was to explore the relationship between functional brain activity (measured by EEG-fMRI) and microstructure (measured by the NODDI), rather than using the NODDI as either input or output. Therefore, while the NODDI itself is not suitable, the resting-state EEG-fMRI data used in the study can be considered a potential test set, albeit one with a relatively simple task paradigm." That's my fault. Is that a lack-of-experience mistake?

  Omg I rechecked the paper, found that Gemini and Grok might be wrong and I told them about it. Guess what? Gemini said "Thank you for your additional information; it corrected a key assumption in my initial analysis. Based on the information from the paper you provided, I confirmed that the "EEG, fMRI and NODDI" dataset does contain synchronized EEG-fMRI data suitable for benchmarking and has been used for performance evaluation in related studies such as NT-ViT. This leads me to adjust my conclusions regarding my evaluation of this dataset.". IT'S SO IMPORTANT TO VERIFY YOUR INFORMATION SOURSE AND NEVER COMPLETELY TRUST AI!!!!!! Oh we really in need of a pro. Found a paper I hadn't checked before, which seemed to be of a higher technical level than mine, did something that I was originally planning to improve, and did a little more original work. Oh, suddenly felt anxious, I have no much time left.

  After recovering and re-examining the work, I realized that their seemingly "impressive" work was nothing more than a stacking of previous research, and I regained my confidence.


  CherryScallion 07.09.25:
C_Scallion 14:13:51
Designed and modified the network: Decode EEG into tensors - Multiple parallel feature branches capture short-term frequency features, long-term and delayed information features, and channel-to-channel connectivity features - Cross-modal attention function - Fusion at the U-Net bottleneck layer - Synthesize fMRI images - Construct whole-brain HRF auxiliary loss. This is the initial implementation, and I'm starting to code.I hope no one sees this project and steals my work, I really put a lot of effort into it。


