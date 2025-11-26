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


CherryScallion 07.09.25: Designed and modified the network: Decode EEG into tensors - Multiple parallel feature branches capture short-term frequency features, long-term and delayed information features, and channel-to-channel connectivity features - Cross-modal attention function - Fusion at the U-Net bottleneck layer - Synthesize fMRI images - Construct whole-brain HRF auxiliary loss. This is the initial implementation, and I'm starting to code. I hope no one sees this project and steals my work, I really put a lot of effort into it. 


When I started working on it, it felt completely different from just thinking and exploring. I needed to define input and output formats, script management, decoding, and a whole host of other tedious tasks. I suddenly understood what my teacher meant when he said, "Even among programmers at major companies, probably only less than 1/3 can actually code an algorithm."


CherryScallion 08.09.2025: Personally, I think a window covering the TR and centered on it would be more reasonable. Furthermore, we should also standardize the number of EEG input channels and temporal resolution. This is necessary for file input, as these standardized formats are essential (using only frequency-frequency plots doesn't present this issue). During our initial slicing preparation, we not only need to slice the EEG and fMRI data and index their names, but also generate a frequency-frequency plot for each EEG slice as U-Net input. We need to develop such a standardization tool first, and we can leave the rest of the process alone for now.


I’ve come up with a promising solution: instead of feeding raw EEG data directly into the Branches, add a preprocessing layer that standardizes the EEG data’s dimensions to suit the characteristics of each Branch. For the self-attention Branch, an attention mask can be used to focus the attention layer on existing information. For the convolution layer focused on frequency features, interpolation can be applied, as EEG data is continuous in a single channel based on my understanding of EEG and convolutional networks. Preprocessing is already required before handling, and interpolation has minimal impact, with convolutional networks being insensitive to random interpolation, making this a reasonable approach. This way, the first half of the U-Net effectively acts as a fourth Branch, and the preprocessing module I mentioned can be used to output time-frequency maps for the U-Net to process. Because I use attention on the channel dimension, I can directly use the mask. In addition, for frequency convolution, the channel dimension can be directly ignored because traversal processing can be used without considering the difference in the number of channels. My only question is whether the convolution layer solution with traversal processing needs to worry about the problem of being unable to train or backpropagation.


CherryScallion 11.09.25: I've been moving and adjusting to my new office space and work schedule these past few days. I'm exhausted, but I'm still working on things. I realized that to bring my idea to life, I don't have to code, but as an engineer, I need to design a sufficiently detailed model blueprint and have a solid understanding and control over my scripting. I've been gradually refining the final version of my model, including the design of the HRF layer. I've now divided my model into two independent modules: the Cherry_Fusion_Net_Beta layer and the HRF constraint layer. The HRF layer is not part of the main Cherry_Fusion_Net network; it's a separate, trainable "post-processing module." The main network first generates fMRI image sequences from EEG data, and then the HRF layer applies physiological corrections to these images.


Two-stage training: First, fully train Cherry_Fusion_Net_Beta without the HRF layer. Using the image sequences generated by the Beta version as input, I come up with the redesigned independent HRF layer, learning how to correct the "imperfect" images into physiologically consistent ones. The HRF layer corrects the currently generated fMRI image by learning from and referencing previous real fMRI images from the same subject. In this way, it adds crucial physiological constraints to the model results without increasing the complexity of the main network. I think the idea of dividing the kernel in HRF layer into A and B is correct, and using a convolutional scheme for the B kernel is a wise choice. However, I am still considering how to design the A kernel. Would convolution be better, or attention? Using the B kernel output as the query really captures the core idea of the HRF layer and ensures that this kernel only "corrects" rather than "reconstructs." I think this is a very good idea. My only concern is that I am a little worried that this network will be difficult to train, which is still debatable in engineering terms. I have not come across any training examples of this type of fusion network.


My current overall model architecture consists of a preprocessing layer, three parallel (logically parallel, computations are performed serially or in parallel depending on the version) feature extraction branches, and a multi-entry U-Net. The multi-branch preprocessing module normalizes the EEG data to a fixed dimension and generates a time tensor and a frequency map. The time tensor is fed into a CNN branch and two self-attention branches to extract EEG features. The frequency map is fed directly into the U-Net encoder front end. A cross-modal attention module then fuses features from all branches, and the U-Net decoder reconstructs an fMRI image. The final version is optimized using a voxel-level loss and HRF layer constraints.
I currently plan to release two versions: Cherry_Fusion_Net_Lite and the flagship Cherry_Fusion_Net_Heavy. Cherry_Fusion_Net_Lite uses serial computation logic to reduce instantaneous video memory consumption, and the parameters of the HRF layer are reduced to accommodate lower-end machines. Most importantly, this version can be debugged on my own computer. If I have the energy and this idea works, I'll complete the Cherry_Fusion_Net_Heavy calculations on a cloud platform. This will be a fully parallelized version with improved parameters. I should be able to have a working demo in about 1-2 weeks.


At this point, I don't have many chances left, and I don't want, to turn back. Even if it may perform poorly in the end, I must make this work, otherwise it will become a lifelong regret for me.


CherryScallion 16.09.25: I went home for a few days and took care of a bunch of stuff at home. I even moved my mom's cat 200 kilometers away. That said, the way they use Fourier transforms to generate time-frequency plots is really clever. Just defining a slicing script and a preprocessor to normalize the slices was enough to give me a headache, and I'm using AI code even. I may encounter more problems in the future, but I do feel like I'm solving them one step at a time, and I'll try to finish them this week.


CherryScallion 21.09.25: Today I did complete the first complete version of Cherry_Fusion_Net_Beta without the HRF layer as planned. I didn't spend much effort because most of it is AI code, and my blueprint is clear enough, not just a concept. But I still need to make sure that this model actually expresses what I designed. I will spend a few days checking and debugging to make sure that this is indeed what I designed. After that, I will deal with the training and optimization issues. This thing does not seem to be very difficult


CherryScallion 23.09.25: When I was reviewing the code, I found that the branch_time module of my preprocessor didn't need to upscale the data to 2s TS, but only needed to align the tensor shape. I thought I was so genius to design this, but I soon realized that my other modules don't need to upscale TS either.


CherryScallion 02.10.2025: I built all the frameworks of the script a few days ago, and successfully ran its initial training the day before yesterday to ensure that it can run normally. What I have to do now is to ensure that the script realizes the function I designed, and there is also the problem of preprocessing. I will review the code in the next few days and gradually find out the implementation in the code. Besides, the training speed is still too slow from the initial trial operation. I wonder if there is any way to speed it up.
God, I feel I can't settle down to review the code, maybe because I'm not good at it, and it takes a lot of effort to understand them. Should I be glad that I still have enough foundation to read?


CherryScallion 03.10.2025: Current version costs about 4 mins and 30s in preparation stage and total 1 hours and 37 mins for a very large dataset (natural observing dataset), which is barely acceptable.


CherryScallion 13.10.2025: I achieved the following scores in this round of pre-training: 


- SSIM (Structural Similarity): 0.2559
- MSE (Mean Squared Error): 0.104965
- Final Validation Loss: 0.425953


I didn't perform any time correction on the data, but this performance is already better than expected, and I think my network has great potential.
Also, I euthanized my cat yesterday, I couldn't bear to see her continue to suffer from her genetic disease.


CherryScallion 23.10.2025: I’ve been working on training and validate the module these days, considering a whole NODDI dataset training costs about 16 hours to finish, my process is too slow. I spend at least 5 days just because the training crashed dure to the memory insufficient or the model didn’t be saved somehow. When I finished this, new problem comes, though I got a 0.6772 in SSIM, a 0.1067 in MSE (Which is very nice), the final image the network outputs appears some unexpected stripe repeating fragments. At first I thought it was run.py who brings the error, but after a few days of troubleshooting, I found it was slice.py, then I have to recheck the slice mechanism and the codes, luckily I think I have solved the problem now, and today I downloaded full Oddball dataset too, so maybe I still do made some progress. I’ll upload new vision of the model on Github once I validated this vision. Maybe I actually don’t have much time in preprocessing data and making a completely new version, I have to change my strategy.

26.11.25 CherryScallion: I've gave up this project, if you're interested in this, feel free to use it. I've changed to another project.
