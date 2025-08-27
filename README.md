# cos801_hw1

Would be much easier to run the notebooks here in Google Colab

Clone the repo and upload the notebook to your google colab space and execute the code from there.

Should your colab environment not have a specific package used here: run '!pip install package_name' to install that package.

Some cells seek to save results to your Drive folder, so do give the code the permission to do or let the error be if you do not want to add random files to your Drive.

1	Approach/Methodology/Data
This report implements a hybrid deep learning approach to distinguish between weeds and crop seedlings by combining Convolutional Neural Networks (CNNs) with advanced classifiers. The methodology consists of 2 main models: CNN (for feature extraction) combined with Support Vector Machine (SVM), and CNN combined with XGBoost. Their performances are compared using standard evaluation metrics.

1.1	CNN Model
A CNN architecture is constructed for feature extraction. The network includes convolutional layers, max-pooling operations, and fully connected layers. Hyperparameters such as the number of filters, kernel sizes, stride lengths, and pooling sizes are tuned experimentally to balance accuracy and computational efficiency. The final dense layer uses a Softmax activation function. To gain insights into feature representation, experiments are conducted with alternative activation functions: ReLU and Leaky ReLU were considered, and their impact on feature maps and classification accuracy is reported.

1.2	CNN + SVM Hybrid Model
In the first classifier model, the CNN is trained up to its last or penultimate layer, where feature embeddings are extracted. These high-dimensional feature vectors are then used to train an SVM classifier. This hybridization leverages the CNN’s ability to learn complex features and the SVM’s strength in margin-based classification. The performance of this model is compared against the XGBoost one to evaluate whether the SVM improves discrimination between weeds and crops.

1.3	CNN + XGBoost Hybrid Model
Like the CNN + SVM model, feature vectors are extracted from the last layer of the CNN. Instead of SVM, an XGBoost classifier is trained on these features. XGBoost is chosen for its capability to handle non-linear relationships and imbalanced datasets effectively, making it suitable for agricultural image classification tasks.

1.4	Evaluation and Metrics
All three models—CNN + SVM, and CNN + XGBoost—are evaluated using standard metrics, including accuracy, precision, recall, F1-score, and ROC-AUC where applicable. Hyperparameters and architectural choices are clearly stated and justified based on empirical performance and computational feasibility. Comparative results highlight the strengths and limitations of each model in weed–crop seedling classification.

1.5	Data
A dataset with 4750 image files was used. These are images of these plant species: Black-grass, Charlock, Cleavers, Common Chickweed, Common wheat, Fat Hen, Loose Silky-bent, Maize, Scentless Mayweed, Shepherds Purse, Small-flowered Cranesbill and Sugar beet. 3 800 of these were used to train the models and 950 of them were used as a validation set. The validation set is necessitated by the fact that the test set had no labels to evaluate the models with.
