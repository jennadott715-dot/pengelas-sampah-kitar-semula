# Recycling Waste Classifier

An image classifier that sorts waste into six classes: cardboard, glass, metal, paper, plastic and trash. This is my first AI project.

## Method
- Dataset: TrashNet by Gary Thung and Mindy Yang (2,527 images), downloaded from Kaggle (feyzazkefe/trashnet)
- Model: MobileNetV2 (transfer learning) with data augmentation and dropout
- Split: 80% training, 20% validation
- Tools: Python, TensorFlow, Google Colab, Gradio

## Results
Validation accuracy is about 85%.

Tests with my own photos:

| Item | Actual | Predicted | Confidence |
|---|---|---|---|
| Creamer can | metal | metal | 97.1% |
| Water bottle | plastic | plastic | 98.5% |
| Lined paper | paper | cardboard | 84.8% |
| Straw | trash | cardboard | 48.9% |
| Bottle box | cardboard | cardboard | 92.1% |
| Chili sauce bottle | glass | glass | 33.1% |

4 of 6 correct, one item per class. The last three tests were run after retraining the model.

## What I learned
- Freezing the pretrained layers made a big difference. Without it, validation accuracy stayed around 20–40%.
- The model can be confident and still wrong, as with the lined paper.

## Future work
- Add more photos of local waste
-  Test more items per class, especially paper, glass and trash
## How to run
Open the notebook in Google Colab, use a T4 GPU and run the cells one by one.
