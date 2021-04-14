Here we highlight work done on the large width limit of neural networks by the creators of the [Neural Tangents](https://github.com/google/neural-tangents) library, and other close collaborators within Google.

## Dynamics and Generalization

[Wide Neural Networks of Any Depth Evolve as Linear Models Under Gradient Descent](https://proceedings.neurips.cc/paper/2019/hash/0d1a9651497a38d8b1c3871c84528bd4-Abstract.html), NeurIPS 2019.  
Synopsis: Infinitely-wide deep networks behave exactly as linear models under SGD.

[Finite Versus Infinite Neural Networks: an Empirical Study](https://proceedings.neurips.cc//paper_files/paper/2020/hash/ad086f59924fffe0773f8d0ca22ea712-Abstract.html), NeurIPS 2020 Spotlight.     

[The Surprising Simplicity of the Early-Time Learning Dynamics of Neural Networks](https://proceedings.neurips.cc//paper_files/paper/2020/hash/c6dfc6b7c601ac2978357b7a81e2d7ae-Abstract.html), NeurIPS 2020.   
Synopsis: Large width network learns a linear model of data in the early stage of training. 

[The large learning rate phase of deep learning: the catapult mechanism](https://arxiv.org/abs/2003.02218), in submission.      
Synopsis: Gradient descent dynamics under small vs large learning rate is separated by a phase transition as networks get wider.

[Disentangling trainability and generalization in deep neural networks](https://arxiv.org/abs/1912.13053), ICML 2020.     

[Sensitivity and generalization in neural networks: an empirical study](https://arxiv.org/abs/1802.08760), ICLR 2018.    

[The Neural Tangent Kernel in High Dimensions: Triple Descent and a Multi-Scale Theory of Generalization](http://proceedings.mlr.press/v119/adlam20a/adlam20a.pdf), ICML 2020.     

[Understanding Double Descent Requires a Fine-Grained Bias-Variance Decomposition](https://proceedings.neurips.cc/paper/2020/file/7d420e2b2939762031eed0447a9be19f-Paper.pdf), NeurIPS 2020.       

[Temperature check: theory and practice for training models with softmax-cross-entropy losses](https://arxiv.org/abs/2010.07344), preprint.

[The Effect of Network Width on Stochastic Gradient Descent and Generalization: an Empirical Study](https://arxiv.org/abs/1905.03776), ICML 2019.      

[Explaining Neural Scaling Laws](https://arxiv.org/abs/2102.06701), ICML 2021 Submission.      


## Correspondences with Gaussian Processes

[Deep Neural Networks as Gaussian Processes](https://arxiv.org/abs/1711.00165), ICLR 2018.     
Synopsis: Infinitely-wide deep neural networks (fully-connected) are in exact correspondence with GPs. Predictions can be obtained via Bayesian inference.

[Bayesian Deep Convolutional Networks with Many Channels are Gaussian Processes](https://arxiv.org/abs/1810.05148), ICLR 2019.     
Synopsis: same result for CNNs.

[Infinite attention: NNGP and NTK for deep attention networks](http://proceedings.mlr.press/v119/hron20a.html), ICML 2020.    
Synopsis: same result for attention. 

[On the infinite width limit of neural networks with a standard parameterization](https://arxiv.org/abs/2001.07301), preprint 2020.   

[Exact posterior distributions of wide Bayesian neural networks](https://arxiv.org/abs/2006.10541), ICML 2020 UDL Workshop; BayLearn 2020.    
Synopsis: Infinitely-wide deep neural networks are in exact correspondence with GPs, after Bayesian inference.

## Software

[Neural Tangents: Fast and Easy Infinite Neural Networks in Python](https://openreview.net/pdf?id=SklD9yrFPS) ([github](https://github.com/google/neural-tangents)), ICLR 2020 spotlight.       

## Mean Field Theory of Signal Propagation

[Deep Information Propagation](https://arxiv.org/abs/1611.01232), ICLR 2017.    

[Mean Field Residual Networks: On the Edge of Chaos](http://papers.nips.cc/paper/6879-mean-field-residual-networks-on-the-edge-of-chaos), NeurIPS 2017.    

[Dynamical Isometry and a Mean Field Theory of CNNs](https://arxiv.org/abs/1806.05393), ICML 2018.    

[Dynamical Isometry and a Mean Field Theory of RNNs: Gating Enables Signal Propagation in Recurrent Neural Networks](https://arxiv.org/abs/1806.05394), ICML 2018.    

[A Mean Field Theory of Batch Normalization](https://arxiv.org/abs/1902.08129), ICLR 2019.    

[Dynamical Isometry and a Mean Field Theory of LSTMs and GRUs](https://arxiv.org/abs/1901.08987), preprint.     

## Applications

[Exploring the Uncertainty Properties of Neural Networks’ Implicit Priors in the Infinite-Width Limit](https://arxiv.org/abs/2010.07355),  ICLR 2021.   

[Towards NNGP-guided Neural Architecture Search](https://arxiv.org/abs/2011.06006), preprint.    

[Dataset Meta-Learning from Kernel-Ridge Regression](https://openreview.net/forum?id=l-PrrQrK0QR), ICLR 2021.       

## Random Matrix Theory and Deep Neural Networks

[The Emergence of Spectral Universality in Deep Networks](https://arxiv.org/abs/1802.09979), AISTATS 2018.   

[Nonlinear random matrix theory for deep learning](http://papers.nips.cc/paper/6857-nonlinear-random-matrix-theory-for-deep-learning), NeurIPS 2017.   

[A Random Matrix Perspective on Mixtures of Nonlinearities in High Dimensions](https://arxiv.org/abs/1912.00827), preprint.      

[Geometry of neural network loss surfaces via random matrix theory](http://proceedings.mlr.press/v70/pennington17a.html), ICML 2017.   

[Resurrecting the Sigmoid in Deep Learning Through Dynamical Isometry: Theory and Practice](http://papers.nips.cc/paper/7064-resurrecting-the-sigmoid-in-deep-learning-through-dynamical-isometry-theory-and-practice), NeurIPS 2017.      

## Other papers:

[Exponential expressivity in deep neural networks through transient chaos](http://papers.nips.cc/paper/6322-exponential-expressivity-in-deep-neural-networks-through-transient-chaos), NeurIPS 2016.   

[On the expressive power of deep neural networks](https://dl.acm.org/citation.cfm?id=3305975), ICML 2017.   

[Statistical mechanics of deep learning](https://www.annualreviews.org/doi/full/10.1146/annurev-conmatphys-031119-050745), Annual Review of Condensed Matter Physics 2020.     
Synopsis: A review paper covering error landscapes, mean field theory of signal propagation, infinite-width networks, and probabilistic models.

[A Correspondence Between Random Neural Networks and Statistical Field Theory](https://arxiv.org/abs/1710.06570), preprint.      

[Information in Infinite Ensembles of Infinitely-Wide Neural Networks](http://proceedings.mlr.press/v118/shwartz-ziv20a.html), Proceedings of The 2nd Symposium on Advances in Approximate Bayesian Inference, 2020


